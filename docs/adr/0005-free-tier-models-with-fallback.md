# 0005: Free-tier models with a fallback chain

Status: Accepted
Date: 2026-12-25

## Context
Atlas must cost nothing to run. Free model tiers are rate limited, and their limits change
over time.

## Decision
A model router gives every agent its model. The default is a Gemini model on the free tier.
When a call is rate limited or times out, the router retries on Groq, then on a local Ollama
model, and records which model answered.

## Consequences
- Atlas keeps working when one provider's quota runs out.
- Answer quality can vary depending on which model answered, which the audit log makes visible.
- Evals and the demo should run on the primary model so results stay comparable.
