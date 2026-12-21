<!-- aurelius-skill: version=1.0.0; sha256=2028ac3913b0e0ba -->
---
name: aurelius-question
description: Create, update, or validate a question (Question) page in an Aurelius documentation site.
---

# Question

Use `aurelius new question <id> --site <dir>` to scaffold a page matching the project schema.

## Fields

- `status` (required): open | blocked | closed
- `blocks`
- `closes_when`
- `closed_by`

## Expected sections

## Question
## Options
## Resolution

## Validation

Run `aurelius check --site <dir> --json` after editing.
