# LLM Agent Dispatcher — Goal, Model & Resource-Aware Routing

A server-side gateway that routes each coding task to the best-fit agent across a fleet of ~10 LLM subscriptions, jointly optimizing for task goal, agent specialty, and remaining resource budgets.

---

## Table of Contents

1. [Overview and Goals](#1-overview-and-goals)
2. [Architecture](#2-architecture)
3. [Behavior](#3-behavior)
4. [Out of Scope](#4-out-of-scope)
5. [Design Decision Rationale](#5-design-decision-rationale)
6. [Definition of Done](#6-definition-of-done)

---

## 1. Overview and Goals

This spec defines: the core routing engine, goal classifier, resource tracker, agent registry, and a dispatch API. It also defines integration points for plugging in arbitrary agent backends.

This spec does NOT define: a chat UI, agent-side SDKs, billing/invoicing, or multi-tenancy.

---

## Problem Statement

- **Status quo:** A stable of ~10 coding agents (Claude Opus, Claude Sonnet, GPT-4, GPT-4 Turbo, Codex, Gemini, etc.) distributed across multiple subscriptions, each with distinct specialties, rate limits, and cost profiles. They're invoked ad-hoc or via simplistic round-robin.
- **Pain:** Agents are under-deployed. A lightweight agent sits idle while a premium agent churns on a trivial linting task. A specialized refactoring agent gets starved because nothing knows it exists. Subscription dollars burn without leverage, and rate-limit exhaustion on one agent cascades into failures when others are free.
- **Solution:** A server-side LLM dispatcher that routes each coding task to the best-fit agent by jointly considering the **goal** (what's being asked), the **model/specialty** (who's good at this), and **remaining resources** (who has budget/tokens/concurrency left).

---

## Design Principles

**Maximize agentic resource deployment.** Every agent should be utilized at its highest-leverage capability. Idle agents and unused budget are waste. Routing decisions should optimize global throughput and capability utilization across the fleet — not local, per-request optimization.

**Goal-aware, not just text-aware.** Route based on task *intent* (refactor, review, generate, explain, debug, test) rather than raw text similarity. Classify the goal first, then match to agent specialty.

**Resource-bound by default.** Never exceed rate limits, token caps, or dollar budgets. When the best agent is depleted, degrade gracefully to the next-best — don't fail the request.

**Observable and auditable.** Every dispatch decision must be explainable. The system must emit a decision trace: "Routed to Agent #7 because: goal=refactor, model=Claude Opus, tokens_remaining=85K, cost_remaining=$12.40."

---

## 2. Architecture

### Component Inventory

| Component | Role |
|-----------|------|
| **Dispatch API** | Accepts incoming coding tasks. Returns agent assignment + proxied response or redirect. |
| **Goal Classifier** | Classifies the task into a goal label (refactor, review, generate, explain, debug, test, other). May be a fast/cheap LLM call or heuristic. |
| **Agent Registry** | Stores agent metadata: endpoint, model, specialties (set of goals it excels at), cost profile (per-token pricing, flat-rate), rate limits, current status. |
| **Resource Tracker** | Near-real-time view of each agent's remaining budget: tokens used/remaining, dollar cap, concurrency slots, rate-limit window state. Updated on every dispatch. |
| **Router / Scheduler** | Core decision engine. Takes goal + registry + resource snapshot → ranks agents by fitness score → returns best available. |
| **Agent Adapters** | Pluggable translation layer per provider (Anthropic, OpenAI, Gemini, etc.) — normalizes request/response shapes. |

### Data Flow

```
Task Request → Dispatch API → Goal Classifier → Router → Agent Adapter → Upstream Agent
                                  ↑               ↑              ↑
                            Agent Registry   Resource Tracker   Response
```

---

## 3. Behavior

```
FUNCTION dispatch(task: TaskRequest) -> DispatchOutcome:

    -- Step 1: Classify the goal
    goal = GOAL_CLASSIFIER.classify(task.prompt, task.context)
    -- goal ∈ {refactor, review, generate, explain, debug, test, other}

    -- Step 2: Get eligible agents
    candidates = AGENT_REGISTRY.filter(
        status=healthy,
        specialties ∩ {goal} is non-empty
    )

    -- Step 3: Filter by resource availability
    available = RESOURCE_TRACKER.filter_available(candidates,
        min_tokens=task.estimated_tokens,
        min_concurrency=1
    )

    IF available is empty:
        -- Degrade: drop specialty requirement, retry
        available = RESOURCE_TRACKER.filter_available(
            AGENT_REGISTRY.filter(status=healthy),
            min_tokens=task.estimated_tokens
        )
        IF available is empty:
            RETURN DispatchOutcome(rejected=true, reason="All agents exhausted")

    -- Step 4: Score and rank
    ranked = ROUTER.score(available, goal=goal, task=task)
    -- Scoring function considers:
    --   specialty_match (0.0-1.0): how well goal matches agent's declared specialties
    --   resource_headroom: normalized tokens/dollars remaining
    --   cost_efficiency: inverse of per-token cost (prefer cheaper when tie)
    --   latency: optional weight for response time SLA

    best = ranked[0]
    trace = DECISION_TRACER.record(goal, candidates, available, ranked, best)

    -- Step 5: Execute via adapter
    adapter = best.adapter
    RESOURCE_TRACKER.reserve(best, estimated_tokens=task.estimated_tokens)
    response = adapter.send(task, agent=best)

    -- Step 6: Reconcile actual usage
    RESOURCE_TRACKER.reconcile(best, actual_tokens=response.usage)

    RETURN DispatchOutcome(
        agent=best.id,
        model=best.model,
        goal=goal,
        response=response,
        trace=trace
    )
```

### Resource Tracker State Machine

```
Agent resource state:
  tokens_remaining: int          -- rolling window tokens left
  dollars_remaining: float       -- monthly/subscription budget left
  concurrent_slots: int          -- currently available
  rate_limit_resets_at: timestamp

Events:
  RESERVE(agent, estimated_tokens) → decrements concurrent_slots by 1, soft-reserves token estimate
  RECONCILE(agent, actual_tokens)  → updates tokens_remaining, dollars_remaining, returns concurrent slot
  REFRESH(agent)                   → resets counters at window boundary (rate-limit reset, billing cycle)
```

---

## 4. Out of Scope

**Chat UI or interactive frontend.** This is a backend service. Exclusion: keeps the surface area minimal and testable. Extension point: expose the Dispatch API over REST/gRPC — any frontend can consume it.

**Agent-side installation or SDK.** The dispatcher assumes agents are already deployed and accessible via HTTP. Exclusion: agent lifecycle management is a separate concern. Extension point: Agent Adapter interface — implement per provider.

**Multi-tenancy.** Single platform team operating their own fleet. Exclusion: avoids tenant isolation complexity. Extension point: add a `tenant_id` dimension to Agent Registry and Resource Tracker.

**Billing, invoicing, cost analytics dashboard.** Exclusion: these are downstream consumers of dispatch telemetry. Extension point: emit structured decision traces + usage events to a configurable sink (webhook, queue, log).

**Dynamic agent discovery.** Agents are registered explicitly (config file or API). Exclusion: avoids service-mesh complexity. Extension point: add a registration webhook that agents call on startup.

---

## 5. Design Decision Rationale

**Why server-side gateway instead of client-side library?**
The resource tracker must maintain global state (concurrency, rate limits, budgets) shared across all consumers. A client-side library would require distributed consensus or stale reads. A centralized gateway gives a single source of truth with sub-millisecond reads.

**Why goal classification as a separate step instead of embedding similarity?**
Embeddings capture semantic similarity but not task intent. "Write a function that sorts a list" and "Why is this sort function broken?" are embedding-close but require different agent specialties (generate vs. debug). An explicit goal classifier — even a cheap/fast one — gives the router a cleaner signal.

**Why degrade instead of queue?**
Queuing adds latency and complexity (TTL, reordering, dead-letter). The fleet has overlapping capabilities by design — the second-best agent is usually good enough. Degradation preserves throughput. If queuing is ever needed, it can layer on top of the dispatch API.

---

## 6. Definition of Done

### 6.1 Architecture

- [ ] Dispatch API accepts task requests and returns agent assignment with proxied response
- [ ] Agent Registry stores agent metadata (model, specialties, cost profile, rate limits, endpoint)
- [ ] Agent adapters exist for at least 2 provider types (Anthropic, OpenAI)
- [ ] Resource Tracker maintains near-real-time token/dollar/concurrency state per agent
- [ ] Goal Classifier outputs a goal label from a fixed taxonomy

### 6.2 Behavior

- [ ] Router scores and ranks agents by specialty match, resource headroom, and cost efficiency
- [ ] When best agent is depleted, request degrades to next-best rather than failing
- [ ] When ALL agents are exhausted, dispatch returns a clear rejection with reason
- [ ] Every dispatch produces a decision trace with goal, candidate scores, selection, and reasoning
- [ ] Resource reservation is reconciled against actual usage after the agent responds

### 6.3 Integration smoke test

```
-- Register two agents: Agent A (specialty: generate, 100 tokens left), Agent B (specialty: review, 50 tokens left)
-- Send task with prompt: "Write a Python function to parse JSON"
-- ASSERT: GOAL_CLASSIFIER returns "generate"
-- ASSERT: Router selects Agent A (specialty match + has tokens)
-- ASSERT: Resource Tracker reserves tokens on Agent A, then reconciles after response
-- ASSERT: Decision trace shows goal=generate, selected=Agent_A, reason=specialty_match+resources

-- Exhaust Agent A (set tokens_remaining=0)
-- Resend same task
-- ASSERT: Router degrades to Agent B (no specialty match but has tokens)
-- ASSERT: Decision trace shows degradation reason=best_agent_exhausted

-- Exhaust both agents
-- Resend
-- ASSERT: Dispatch returns rejection with reason="All agents exhausted"
```
