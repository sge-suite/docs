<!-- aurelius-skill: version=1.0.0; sha256=9be492b6390338d2 -->
---
name: aurelius-decision
description: Create, update, or validate a decision (Decision (ADR)) page in an Aurelius documentation site.
---

# Decision (ADR)

Use `aurelius new decision <id> --site <dir>` to scaffold a page matching the project schema.

## Fields

- `status` (required): proposed | accepted | deprecated | superseded
- `date`
- `supersedes`
- `superseded_by`

## Expected sections

## Context
## Decision
## Consequences

## Validation

Run `aurelius check --site <dir> --json` after editing.
