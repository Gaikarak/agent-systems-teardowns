# Durable State Machine Agent (LangGraph + Temporal)

An agent that loops, branches, checkpoints, and resumes from the **exact node** after a hard crash or a multi-day human pause. There is no `while True` anywhere: loops are graph edges bounded by an attempt budget.

## Architecture

```mermaid
flowchart LR
  S([start]) --> P[plan] --> A[act] --> E[evaluate]
  E -- "score < 1 and attempts left" --> A
  E -- "score >= 1" --> AP[approval: interrupt]
  E -- "budget exhausted" --> F[finish]
  AP -- "human decision (days later)" --> F --> X([end])
```

Two layers, on purpose:

| Layer | Owns | Survives |
|---|---|---|
| LangGraph + SQLite checkpointer | per-node state inside one run | process crash (state persisted after every node) |
| Temporal workflow | retries, the approval wait as a durable timer, fail-closed timeout | worker restarts, deploys, a 3-day pause costing nothing |

## What is verified (`python -m pytest`, 5 tests, all pass)

* **Hard crash**: a real subprocess is `os._exit(137)`-killed *inside* node `act#1`. A fresh process resumes; `plan`, `act#0`, `evaluate` are **not** re-run (asserted via an fsync'd side-effect ledger).
* **Pause across process exit**: run stops at `approval`, a new process delivers the decision, nothing before it re-runs.
* **Temporal 3-day pause** (time-skipping test env): approve after 3 days → `approved`; no signal → fails closed to `rejected`.

## Teardown

**What broke / what I learned**
* The crashed node runs **twice** (test asserts `act#1` count == 2). The side effect happens before the checkpoint write, so durability here is *at-least-once per node*, not exactly-once. Anything with real-world effects needs an idempotency key. This is the inherent trade-off of checkpoint-after-node.
* A resume must call `invoke(None, config)`; passing the initial state again silently restarts the run. The Temporal activity guards this by checking for an existing checkpoint first.

**Costs**: no LLM spend, since `act` is a deterministic stand-in. Operationally, a waiting run costs one SQLite row and one Temporal timer.

**Scope**: a compact reference implementation. `plan`/`act` are plain functions, so dropping in a model call is a one-line change. SQLite checkpointer by default; swap in the Postgres saver for multi-worker deployments. The Temporal flow is exercised with the official time-skipping test environment.

## Run
```
pip install -r requirements.txt && python -m pytest -q
```

## What CI caught after publishing

The first CI run failed `test_hard_crash_mid_run_resumes_at_exact_node`: after a hard kill at `act#1`, the resumed run executed `act#0` a second time. The cause is LangGraph's `durability` option, which defaults to `"async"` in current versions. The checkpoint for step N is written while step N+1 is already running, so a kill in between loses it. The test had passed on a developer machine only because of timing.

The fix is one constant, `DURABILITY = "sync"`, passed to every `invoke`, so each finished step is on disk before the next starts. The cost is a synchronous write per step, which is the right trade for an agent whose purpose is to survive crashes. The crash test now passes on both CI Python versions, and the platform built on top of this (concord) uses the same setting.
