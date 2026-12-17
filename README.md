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

82 automated tests across the eight projects.

## Flagships

| Repo | Build | Teardown |
|---|---|---|
| [concord-agent-platform](https://github.com/Gaikarak/concord-agent-platform) | **Start here.** One durable, approval-gated platform composed from all of the repos below plus regdoc-rag: [live demo](https://concord-agent-platform.onrender.com) | [system design](https://github.com/Gaikarak/concord-agent-platform/blob/main/docs/ARCHITECTURE.md), [decision records](https://github.com/Gaikarak/concord-agent-platform/tree/main/docs/adr) |
| [regdoc-rag](https://github.com/Gaikarak/regdoc-rag) | Citation-grounded Q&A over FDA regulations: hybrid retrieval, cross-reference graph, calibrated abstention, eval-gated CI, [live demo](https://regdoc-rag.onrender.com) | [system design](https://github.com/Gaikarak/regdoc-rag/blob/main/docs/ARCHITECTURE.md), [decision records](https://github.com/Gaikarak/regdoc-rag/tree/main/docs/adr) |
