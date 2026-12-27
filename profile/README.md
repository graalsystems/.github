# GRAAL.SYSTEMS

**Open-source platforms for AI agents under human control, their memory and sovereign data, self-hosted inside your perimeter.**
Everything here is Apache 2.0, runs on your Kubernetes (or a laptop with Docker), and works with the
agents and tools you already use.

| | Project | What it is |
| :-- | :-- | :-- |
| 🤖 | **[Tranibor](https://github.com/graalsystems/tranibor)** | AI agents for real work, on your own infrastructure. Agents do the steps, people make the calls, the platform checks: workflows carried by Claude Code, Codex, Gemini CLI or your own agent (ACP, MCP, A2A), with gates written as code, capped budgets and re-authenticated human approvals. |
| 🧩 | **[Tranibor agents](https://github.com/graalsystems/tranibor-agents)** | 59 plugins for Tranibor: ready-to-install agents (IT operations, software delivery, finance, HR, documents) and connectors (CRM, documents, social publishing), each a signed OCI plugin with its skills, evals and MCP servers. |
| 🗄️ | **[Lacydon](https://github.com/graalsystems/lacydon)** | The open-source core of graal Data Platform: from source to model in production on your own infrastructure. Iceberg lakehouse, Trino, Spark, low-code pipelines that export to code, notebooks, MLflow, driven by your teams and by AI agents over MCP. |
| 🧠 | **[Ecphoria](https://github.com/graalsystems/ecphoria)** | Open-source memory for AI agents: bi-temporal memories with deduplication, contradiction resolution and hybrid search, in a single self-hosted Rust binary. MCP-native, with a Mem0-compatible API and an evaluation you can run yourself. |

### Try it in two commands

```bash
git clone https://github.com/graalsystems/tranibor.git && cd tranibor
docker compose up   # then http://localhost:3000
```

No model key needed: agents are simulated, everything else is real.

### Get involved

- ⭐ Star a project to follow its releases.
- Pick a [good first issue](https://github.com/graalsystems/tranibor/issues?q=is%3Aopen+label%3A%22good+first+issue%22),
  or write your first agent as a [plugin](https://github.com/graalsystems/tranibor-agents#your-first-plugin).
- Documentation: [Agentic Platform](https://graal.systems/en/docs/agentic-platform) ·
  [Data Platform](https://graal.systems/en/docs/data-platform)
- Security reports: **security@graal.systems**, never in a public issue.
