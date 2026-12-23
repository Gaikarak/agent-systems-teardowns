# Agent Systems Teardowns

Eight infrastructure builds for production agents, each with tests and a written teardown: architecture diagram, what is verified, what broke, and cost notes. The theme: agents that survive failure, not demos that survive one happy path.

```mermaid
flowchart LR
  subgraph Reliability
    L[lazarus<br/>durable agents]
    T[tollgate<br/>approval gate]
  end
  subgraph Tooling
    P[pgmcp-raw<br/>MCP, no SDK]
    Q[quarantine<br/>code sandbox]
  end
  subgraph Cognition
    M[mnemosyne<br/>memory tiers]
    C[covenant<br/>typed swarm]
  end
  subgraph Operations
    B[blackbox<br/>trajectory CI gate]
    H[thrift<br/>cost-aware gateway]
  end
```

| Repo | Build | Teardown |
|---|---|---|
| [lazarus-durable-agents](https://github.com/Gaikarak/lazarus-durable-agents) | LangGraph + Temporal agent that resumes from the exact node after a crash or a 3-day pause | [read](teardowns/01-lazarus-durable-agents.md) |
| [pgmcp-raw](https://github.com/Gaikarak/pgmcp-raw) | Raw JSON-RPC MCP server for Postgres, scoped auth, no SDK | [read](teardowns/02-pgmcp-raw.md) |
| [mnemosyne-agent-memory](https://github.com/Gaikarak/mnemosyne-agent-memory) | Scratchpad, episodic summaries and semantic recall with TTL eviction | [read](teardowns/03-mnemosyne-agent-memory.md) |
| [covenant-typed-swarm](https://github.com/Gaikarak/covenant-typed-swarm) | Researcher/Coder/Reviewer passing hash-chained, strictly typed state | [read](teardowns/04-covenant-typed-swarm.md) |
| [tollgate-approval-gate](https://github.com/Gaikarak/tollgate-approval-gate) | Slack approval gate with resume-after-days and a tamper-evident audit trail | [read](teardowns/05-tollgate-approval-gate.md) |
| [quarantine-code-sandbox](https://github.com/Gaikarak/quarantine-code-sandbox) | AST validation plus a no-network, resource-capped container for AI-written code | [read](teardowns/06-quarantine-code-sandbox.md) |
| [blackbox-trajectory-gate](https://github.com/Gaikarak/blackbox-trajectory-gate) | CI gate replaying 100 golden trajectories, blocking path regressions | [read](teardowns/07-blackbox-trajectory-gate.md) |
| [thrift-llm-gateway](https://github.com/Gaikarak/thrift-llm-gateway) | Router, semantic cache, circuit breakers and OpenTelemetry tracing | [read](teardowns/08-thrift-llm-gateway.md) |

90 automated tests across the eight projects, run by CI on Python 3.11 and 3.12 for every push. The CI also runs the pgmcp-raw tests against a real Postgres 16 service and the quarantine test that starts a real Docker container.

## What running it in CI found

Putting every repo behind CI and a benchmark turned up real defects and one large speed-up. Each is fixed and pinned by a test.

- **lazarus: a lost checkpoint.** Current LangGraph persists checkpoints asynchronously by default, so a hard kill lost the last finished step and the resumed run repeated it. CI caught it; every invoke now requests synchronous checkpoints ([details](teardowns/01-lazarus-durable-agents.md)).
- **thrift: cache lookups scaled with cache size.** A lookup scanned every entry and re-ran a regex on each. With a `(scope, literals)` index and lazy expiry, the median miss at 2,000 entries dropped from 16.6 ms to 6 microseconds, and from 20.9 ms to 3.2 ms in the adversarial case where no prompt contains a number ([details](teardowns/08-thrift-llm-gateway.md)).
- **blackbox: failures that looked identical.** A refund of 15 versus 30 was reported as the same two tool names on both sides. The report now prints the pinned arguments of each side-effect call.
- **pgmcp-raw: the Postgres path had never run in a test.** It now runs against a real Postgres 16 in CI and passes (scoped reads, bound parameters, the read-only transaction boundary, statement timeout).
- **concord: vendored code is now provably the pinned code.** CI downloads each pinned commit and compares every vendored file byte for byte.

## Flagships

| Repo | Build | Teardown |
|---|---|---|
| [concord-agent-platform](https://github.com/Gaikarak/concord-agent-platform) | **Start here.** One durable, approval-gated platform composed from all of the repos below plus regdoc-rag: [live demo](https://concord-agent-platform.onrender.com) | [system design](https://github.com/Gaikarak/concord-agent-platform/blob/main/docs/ARCHITECTURE.md), [decision records](https://github.com/Gaikarak/concord-agent-platform/tree/main/docs/adr) |
| [regdoc-rag](https://github.com/Gaikarak/regdoc-rag) | Citation-grounded Q&A over FDA regulations: hybrid retrieval, cross-reference graph, calibrated abstention, eval-gated CI, [live demo](https://regdoc-rag.onrender.com) | [system design](https://github.com/Gaikarak/regdoc-rag/blob/main/docs/ARCHITECTURE.md), [decision records](https://github.com/Gaikarak/regdoc-rag/tree/main/docs/adr) |

<a href="https://github.com/Gaikarak"><img src="https://raw.githubusercontent.com/Gaikarak/relapse/main/docs/images/signature.svg" alt="Designed and developed by Ak" width="260"></a>
