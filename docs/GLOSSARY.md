# Glossary

Plain-English definitions of the terms used across the Atlas docs and code.

## MCP (Model Context Protocol)

| Term | Meaning |
| --- | --- |
| **MCP** | An open standard for packaging tools and data so any AI application can discover and use them. |
| **Host** | The application the user talks to, which runs the model. In Atlas: the agent program. |
| **Client** | A connector inside the host that talks to one MCP server. In Atlas: ADK's `McpToolset`. |
| **Server** | A separate program that exposes capabilities over MCP. In Atlas: `gmail_mcp`, `calendar_mcp`, and so on. |
| **Tool** | An action the model can choose to call, such as `list_events`. |
| **Resource** | Read-only data addressed by a URI, such as `calendar://today`. The application decides when to load it. |
| **Prompt** | A reusable prompt template exposed by a server, such as `daily_briefing`. The user chooses it. |
| **Transport** | How client and server exchange messages. **stdio** runs the server as a local subprocess; **streamable HTTP** runs it as a network service. |
| **FastMCP** | The part of the MCP Python SDK that turns decorated Python functions into tools, resources and prompts. |
| **JSON-RPC 2.0** | The simple JSON request and response format MCP messages use. |

## Agents and orchestration

| Term | Meaning |
| --- | --- |
| **Function calling** | A model's ability to reply with a structured request to call a named tool with arguments. MCP builds on it. |
| **Agent** | A model in a loop: it reads the goal, calls tools, reads the results and decides what to do next. |
| **Google ADK** | Google's Agent Development Kit, the Python framework Atlas uses to build and run agents. |
| **LlmAgent** | An ADK agent driven by a model that decides its own next step. |
| **SequentialAgent** | An ADK workflow agent that runs its sub-agents one after another, in a fixed order. |
| **ParallelAgent** | An ADK workflow agent that runs its sub-agents at the same time. |
| **AgentTool** | Wraps an agent so another agent can call it like a tool. |
| **Session state** | Shared key-value memory for one conversation; agents pass results to each other through it. |
| **output_key** | Tells an ADK agent to save its final answer into session state under that key. |
| **Coordinator** | Atlas's top-level agent; it decides which specialists to call and writes the final answer. |
| **Specialist agent** | An agent that handles one data source, such as the mail agent. |
| **Briefing workflow** | Atlas's fixed flow for the daily briefing: three specialists in parallel, then a synthesizer. |
| **Synthesizer** | The agent that turns the specialists' findings into one cited briefing. |

## Models

| Term | Meaning |
| --- | --- |
| **LiteLLM** | A library that gives one interface to many model providers. |
| **Model router** | Atlas's component that picks a model per call and falls back to another when one fails. |
| **Rate limit (HTTP 429)** | The provider's signal that you have sent too many requests for your quota. |
| **Fallback chain** | The ordered list of models to try next: Gemini, then Groq, then local Ollama. |
| **RAG** | Retrieval-augmented generation: find relevant document chunks first, then give them to the model. |

## Safety and governance

| Term | Meaning |
| --- | --- |
| **Callback** | Code ADK runs before or after a model or tool call, used for policy checks and logging. |
| **Tool confirmation** | ADK's built-in pause that asks a human to approve a tool call before it runs. |
| **Approval token** | Proof of approval that a write tool's server checks before acting. |
| **Least privilege** | Give each part of the system only the access its job needs. |
| **Defence in depth** | Several independent controls, so one failure is not enough to cause harm. |
| **PII** | Personally identifiable information: names, emails, phone numbers, account numbers. |
| **Masking** | Replacing PII with placeholder tokens such as `<PERSON_2>` before text leaves a server. |
| **Presidio** | Microsoft's open-source library for detecting and masking PII. |
| **Prompt injection** | Text inside data (such as an email) that tries to make the model follow it as an instruction. |
| **Audit log** | An append-only record of every tool call: who, what, when, and whether it was approved. |
| **OAuth scope** | A named permission an app requests, such as read-only mail access. |

## Quality

| Term | Meaning |
| --- | --- |
| **Eval** | A repeatable test of the agent's behaviour, scored with a metric. |
| **Tool trajectory** | The sequence of tool calls an agent made; compared against the expected sequence. |
| **Grounding** | Whether each claim in an answer is backed by data a tool actually returned. |
| **MLflow** | An open-source tool for tracking experiment runs and their scores over time. |
