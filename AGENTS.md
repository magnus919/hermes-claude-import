# AGENTS.md

## Scope

This repository is one standalone Hermes skill plus its stdlib parser. Keep it that way: no runtime dependencies, services, or generated export data.

## Layout

- `SKILL.md` — the Hermes import procedure and user-facing guardrails.
- `scripts/claude_parse.py` — read-only CLI parser; its JSON output is the public contract.
- `tests/test_claude_import.py` — parser and CLI regression coverage.

## Change Rules

- Preserve every unit field: `content`, `source`, `source_type`, `conversation_uuid`, `conversation_name`, `timestamp`, and `updated_at`.
- Do not commit Claude exports, parsed output, personal data, or credentials.
- Keep the parser Python-stdlib-only unless a concrete export format requires otherwise.
- Keep `SKILL.md`, `README.md`, and CLI behavior aligned. The skill imports through Hermes's `memory` tool; the parser must not write to any memory provider.

## Verify

```bash
python3 -m pip install -e '.[dev]'
python3 -m pytest -q
python3 scripts/claude_parse.py --help
```
