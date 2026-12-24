# 0002: Google ADK for orchestration

Status: Accepted
Date: 2026-12-25

## Context
Atlas needs an agent framework with sub-agents, workflow agents, session state, callbacks
around tool calls, human confirmation and an evaluation harness.

## Decision
Use Google's Agent Development Kit (ADK) in Python. Connect to MCP servers through its
`McpToolset`, and reach non-Google models through its LiteLLM wrapper.

## Consequences
- Sequential and parallel workflow agents, callbacks, tool confirmation and evals come built in.
- Model choice stays open through LiteLLM, so the framework does not lock in one provider.
- ADK is young and changes quickly, so versions are pinned and upgrades are deliberate.
