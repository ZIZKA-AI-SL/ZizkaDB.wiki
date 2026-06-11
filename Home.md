Welcome to the ZizkaDB wiki!
# ZizkaDB Wiki

**The operational database for AI agents** — causal lineage, semantic search, time travel, and fleet dashboards.

| Resource | Link |
|----------|------|
| Live product | [db.zizka.ai](https://db.zizka.ai) |
| Interactive docs | [db.zizka.ai/docs](https://db.zizka.ai/docs) |
| API explorer | [db.zizka.ai/swagger](https://db.zizka.ai/swagger) |
| GitHub | [Zizka-ai/ZizkaDB](https://github.com/Zizka-ai/ZizkaDB) |
| PyPI SDK | [zizkadb-sdk](https://pypi.org/project/zizkadb-sdk/) |
| PyPI MCP | [zizkadb-mcp](https://pypi.org/project/zizkadb-mcp/) |
| npm SDK | [zizkadb-sdk](https://www.npmjs.com/package/zizkadb-sdk) |

---

## What is ZizkaDB?

ZizkaDB stores **every agent decision as an event** with optional `parent_id` links, so you can:

| Need | Primitive |
|------|-----------|
| Why did the agent do that? | `why(event_id)` |
| What did it know at 2pm Tuesday? | `at(agent, timestamp)` |
| Find similar past failures | `search()` / `context_for()` |
| Is this agent drifting? | Behavioral baseline + dashboard |

---

## Quick start

1. [Sign up](https://db.zizka.ai/signup)
2. **Dashboard → Create agent** (e.g. `my-bot`) — copy API key once
3. `pip install zizkadb-sdk`
4. Log with the **same agent name** as in the dashboard
5. Events appear at [db.zizka.ai/dashboard](https://db.zizka.ai/dashboard)

**Golden rule:** agent name in code = agent name in dashboard (or use a tenant-wide key — see [[Agents-and-API-Keys]])

---

## Wiki pages

- [[Getting-Started]]
- [[Agents-and-API-Keys]] ← **read this for API keys**
- [[Python-SDK]]
- [[TypeScript-SDK]]
- [[MCP-and-Cursor]]
- [[REST-API]]
- [[Multi-Agent-Apps]]
- [[Self-Hosting]]
- [[Production-Deployment]]
- [[Troubleshooting]]
- [[Architecture]]


Wiki page title | Copy from file
-- | --
Getting-Started | wiki/Getting-Started.md
Agents-and-API-Keys | wiki/Agents-and-API-Keys.md
Python-SDK | wiki/Python-SDK.md
TypeScript-SDK | wiki/TypeScript-SDK.md
MCP-and-Cursor | wiki/MCP-and-Cursor.md
REST-API | wiki/REST-API.md
Multi-Agent-Apps | wiki/Multi-Agent-Apps.md
Self-Hosting | wiki/Self-Hosting.md
Production-Deployment | wiki/Production-Deployment.md
Troubleshooting | wiki/Troubleshooting.md
Architecture | wiki/Architecture.md




Wiki page title | Copy from file
-- | --
Getting-Started | wiki/Getting-Started.md
Agents-and-API-Keys | wiki/Agents-and-API-Keys.md
Python-SDK | wiki/Python-SDK.md
TypeScript-SDK | wiki/TypeScript-SDK.md
MCP-and-Cursor | wiki/MCP-and-Cursor.md
REST-API | wiki/REST-API.md
Multi-Agent-Apps | wiki/Multi-Agent-Apps.md
Self-Hosting | wiki/Self-Hosting.md
Production-Deployment | wiki/Production-Deployment.md
Troubleshooting | wiki/Troubleshooting.md
Architecture | wiki/Architecture.md

