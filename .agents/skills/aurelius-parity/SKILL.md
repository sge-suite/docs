<!-- aurelius-skill: version=1.0.0; sha256=e8fe9065f2f9db96 -->
---
name: aurelius-parity
description: Review and synchronize out-of-date translations flagged by Aurelius parity checks (pt-BR, en).
---

# Translation parity

Run `aurelius check --site <dir> --json` to list `i18n-missing-translation`, `i18n-stale-section`, and `i18n-glossary-mismatch` issues.

## Commands

- `aurelius i18n sync --site <dir> --doc <id> --locale <locale> [--section <sec>]` after translating.
- `aurelius i18n ack --site <dir> --doc <id> [--section <sec>]` to absorb minor typo edits without re-translating.
