<!-- aurelius-skill: version=1.0.0; sha256=ff8cfbb19570a500 -->
---
name: aurelius-proposal
description: Create, update, or validate a proposal (Proposal (RFC/Pitch)) page in an Aurelius documentation site.
---

# Proposal (RFC/Pitch)

Use `aurelius new proposal <id> --site <dir>` to scaffold a page matching the project schema.

## Fields

- `status` (required): draft | review | approved | rejected
- `appetite`

## Expected sections

## Motivation
## Drawbacks
## Alternatives
## No-gos

## Validation

Run `aurelius check --site <dir> --json` after editing.
