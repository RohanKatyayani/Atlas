# 0004: Human approval for every write, enforced twice

Status: Accepted
Date: 2026-12-25

## Context
Two tools change the outside world: `send_email` and `create_event`. A model can be wrong,
or be manipulated by text inside an email, into calling them.

## Decision
Every write needs explicit approval from the user. It is enforced in two independent places:
ADK's tool confirmation pauses the run in the agent, and the MCP server refuses any write
that does not carry a valid approval token.

## Consequences
- A single bug or misconfiguration in either layer is not enough to send mail.
- Writes are slower by design, since a person has to respond.
- Approval tokens add a small amount of state and code to each write tool.
