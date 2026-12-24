# Architecture decision records

Short records of the decisions that shape Atlas: the context, what was decided, and what it
costs. A new record is added whenever a decision would surprise someone reading the code
later. Records are never edited after they are accepted; a changed decision gets a new
record that supersedes the old one.

| ADR | Decision | Status |
| --- | --- | --- |
| [0001](0001-one-mcp-server-per-data-source.md) | One MCP server per data source | Accepted |
| [0002](0002-google-adk-for-orchestration.md) | Google ADK for orchestration | Accepted |
| [0003](0003-fixed-workflow-and-llm-routing.md) | Fixed workflow for briefings, LLM routing for open questions | Accepted |
| [0004](0004-human-approval-for-writes.md) | Human approval for every write, enforced twice | Accepted |
| [0005](0005-free-tier-models-with-fallback.md) | Free-tier models with a fallback chain | Accepted |
| [0006](0006-demo-account-with-fictional-data.md) | Demo account with fictional data only | Accepted |

Template: [template.md](template.md)
