# Atlas: High Level Design

Author: Rohan Katyayani. Last updated 25 December 2026.

This document explains **what Atlas is, what it is made of and how the parts talk to each
other**, without implementation detail. For tool contracts, schemas and file layout, see the
[Low Level Design](LLD.md).

## 1. Problem

Knowledge workers start every day by checking several systems one by one: inbox, calendar,
shared documents, and domain tools such as a risk model. Each check is quick, but together
they eat the first hour and still miss connections between them ("the borrower in this email
is in my 3pm meeting, and their risk score just changed").

## 2. Solution in one paragraph

Atlas is a text-based chief of staff. You ask a question in plain English. A coordinator
agent decides which specialist agents to involve, each specialist reads from exactly one
data source through its own MCP server, and the coordinator combines what they found into
one answer where every claim cites its source. Anything that changes the outside world, such
as sending an email or booking a meeting, waits for your explicit approval.

## 3. Goals and non-goals

| Goals | Non-goals (v1) |
| --- | --- |
| One question returns a cited answer drawn from several sources | Voice interface |
| Each data source is an independent, reusable MCP server | Real personal data (a demo account with fictional data is used) |
| No write action without human approval | Multi-user tenancy and production hosting |
| Every tool call is auditable | Mobile app |
| Quality is measured by evals, not claimed | Paid infrastructure (the whole stack runs free) |

## 4. Users and use cases

| Use case | Example question | Sources involved |
| --- | --- | --- |
| Daily briefing | "What's going on today?" | Mail, Calendar, Knowledge |
| Meeting prep | "Prep me for my 3pm." | Calendar, Mail, Knowledge |
| Cross-source question | "Is the borrower in Priya's thread risky?" | Mail, Risk |
| Assisted action | "Reply to Priya and offer Thursday at 4." | Mail, Calendar (write, needs approval) |

## 5. System context

Atlas sits between one user and four data sources. Model providers are external services
the agent calls for reasoning; they never talk to the data sources directly.

```mermaid
flowchart LR
    user(["User"])
    atlas["Atlas"]
    gmail[("Gmail API")]
    gcal[("Google Calendar API")]
    docs[("Document store")]
    risk[("Credit risk model")]
    llm["Model providers: Gemini, Groq, Ollama"]

    user -- "question / approval" --> atlas
    atlas -- "cited answer / approval request" --> user
    atlas --> gmail
    atlas --> gcal
    atlas --> docs
    atlas --> risk
    atlas <--> llm
```

## 6. Building blocks

Atlas is split into an **agent layer**, which reasons and decides, and a **tool layer**,
which owns data access. The two layers only meet over the MCP protocol.

```mermaid
flowchart TB
    subgraph agent["Agent layer (Google ADK)"]
        coord["Coordinator"]
        brief["Briefing workflow"]
        mailA["Mail agent"]
        calA["Calendar agent"]
        kbA["Knowledge agent"]
        riskA["Risk agent"]
        router["Model router"]
        guard["Safety callbacks"]
    end

    subgraph tools["Tool layer (MCP servers)"]
        gmailS["gmail_mcp"]
        calS["calendar_mcp"]
        kbS["knowledge_mcp"]
        riskS["risk_mcp"]
    end

    coord --> brief
    coord --> mailA
    coord --> calA
    coord --> kbA
    coord --> riskA
    brief --> mailA
    brief --> calA
    brief --> kbA
    mailA -- MCP --> gmailS
    calA -- MCP --> calS
    kbA -- MCP --> kbS
    riskA -- MCP --> riskS
    coord -.-> router
    coord -.-> guard
```

| Component | Responsibility |
| --- | --- |
| Coordinator | Understands the question, picks specialists, composes the cited answer |
| Briefing workflow | Fixed flow for the daily briefing: three specialists in parallel, then a summary step |
| Specialist agents | One per data source; each can only see its own server's tools |
| Model router | Chooses the model for each call and falls back when a provider fails |
| Safety callbacks | Policy checks, approval gate and audit logging around every tool call |
| MCP servers | Own all data access: validate input, call the API, mask personal data, return results with a source id |

## 7. How a request flows

```mermaid
sequenceDiagram
    actor U as User
    participant C as Coordinator
    participant S as Specialist agent
    participant M as MCP server
    participant X as External API

    U->>C: Question
    C->>C: Decide which specialists to involve
    C->>S: Delegate sub-task
    S->>M: Tool call (logged and policy checked)
    M->>X: API request
    X-->>M: Raw data
    M-->>S: Masked result with source id
    S-->>C: Findings
    C-->>U: Cited answer
    Note over C,U: A write action pauses here and asks the user to approve first
```

## 8. Key design decisions

Each decision has a short record in [docs/adr](adr/).

| Decision | Why |
| --- | --- |
| One MCP server per data source | Sources stay independent, reusable and separately testable |
| Two orchestration styles: fixed workflow and LLM routing | Predictable and cheap where the plan never changes, flexible where it does |
| Least privilege per agent | A confused or manipulated agent can only touch its own source |
| Human approval for every write | Nothing irreversible happens without a person saying yes |
| Free-tier models with a fallback chain | Zero running cost without depending on a single provider |
| Demo account with fictional data | No real personal data ever reaches a model |

## 9. Quality attributes

| Attribute | Target | How it is achieved |
| --- | --- | --- |
| Correctness | Every claim cites a source | Source ids on every tool result; grounding eval |
| Safety | Zero unapproved writes | Approval gate in the agent plus approval tokens in the server |
| Privacy | No raw personal data in prompts or logs | Masking inside each MCP server; masked audit log |
| Latency | Briefing in under 30 seconds | Parallel fan-out; time is the slowest branch, not the sum |
| Availability | Survives one model provider failing | Model router fallback chain |
| Cost | Zero | Open-source stack and free tiers only |

## 10. Deployment view (v1)

Everything runs locally with Docker Compose: one container for the agent and API, one per
MCP server, and one for MLflow. Model providers are reached over the internet; Ollama can
run on the same machine as an offline fallback.

```mermaid
flowchart LR
    subgraph host["Developer machine (Docker Compose)"]
        ui["Chat UI"]
        api["Agent + API"]
        s1["gmail_mcp"]
        s2["calendar_mcp"]
        s3["knowledge_mcp"]
        s4["risk_mcp"]
        ml["MLflow"]
        db[("SQLite: sessions and audit")]
    end
    cloud["Gemini / Groq"]
    google["Google APIs"]

    ui --> api
    api --> s1 & s2 & s3 & s4
    api --> db
    api --> ml
    api --> cloud
    s1 & s2 --> google
```

## 11. Risks

| Risk | Mitigation |
| --- | --- |
| Free-tier model quota runs out | Fallback to Groq, then local Ollama; cache repeated calls |
| Prompt injection inside an email | Tool results treated as untrusted data; dedicated eval set |
| Framework APIs change | Versions pinned; changelog checked before upgrades |
| OAuth tokens expire in testing mode | Clear `AUTH_EXPIRED` error and a one-command re-auth script |

## 12. Related documents

- [Low Level Design](LLD.md): tool contracts, orchestration detail, audit schema, evals
- [Architecture decision records](adr/)
- [Threat model](THREAT_MODEL.md)
- [Development setup](SETUP.md)
- [Glossary](GLOSSARY.md)
