# 0006: Demo account with fictional data only

Status: Accepted
Date: 2026-12-25

## Context
Mail and calendar are among the most personal data a person has. On free tiers, model
providers do not always guarantee that prompts are kept out of product improvement.

## Decision
Atlas only ever connects to a dedicated demo Google account, seeded by a script with
fictional mail, meetings and documents. No real personal data is used anywhere.

## Consequences
- The project can be demoed and published openly with no privacy risk.
- The seed data has to be realistic enough to exercise every eval case.
- OAuth runs in testing mode, so refresh tokens expire after 7 days and need a re-auth script.
