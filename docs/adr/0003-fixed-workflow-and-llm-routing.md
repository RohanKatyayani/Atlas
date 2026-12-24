# 0003: Fixed workflow for briefings, LLM routing for open questions

Status: Accepted
Date: 2026-12-25

## Context
Some requests always need the same steps (the daily briefing). Others depend entirely on the
question ("is the borrower in this thread risky?").

## Decision
The daily briefing is a fixed workflow: mail, calendar and knowledge agents run in parallel,
then a synthesizer writes the answer. Open questions go to a coordinator agent that decides
which specialists to call, with the briefing workflow available to it as one of its tools.

## Consequences
- The briefing is predictable, cheaper and easy to test, and its latency is the slowest
  branch rather than the sum of all three.
- Open questions stay flexible, at the cost of extra model calls and less predictable paths.
- Two styles to understand and test instead of one.
