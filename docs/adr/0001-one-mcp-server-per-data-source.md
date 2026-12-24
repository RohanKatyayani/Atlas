# 0001: One MCP server per data source

Status: Accepted
Date: 2026-12-25

## Context
Atlas reads from mail, calendar, documents and a risk model. The tools could live inside the
agent as plain Python functions, or in one shared server, or in one server per source.

## Decision
Each data source gets its own MCP server, in its own package and container. The agent never
imports server code; it only talks to servers over MCP.

## Consequences
- Each server can be built, tested and replaced on its own, and reused by any MCP client.
- Permissions follow structure: an agent connected to one server cannot reach the others.
- More moving parts: four processes to run, and a network hop on every tool call.
