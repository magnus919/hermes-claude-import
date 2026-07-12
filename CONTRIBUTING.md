# Contributing

Small, focused pull requests are welcome.

## Before opening a PR

```bash
python3 -m pip install -e '.[dev]'
python3 -m pytest -q
```

- One problem per PR.
- Preserve the parser's JSON fields unless the PR documents a compatibility change.
- Never include a Claude export, parsed import output, credentials, or other personal data.
- Update `README.md` or `SKILL.md` when changing CLI or import behavior.
- Disclose AI assistance in the PR body when used.

For bugs, include the export shape involved and a minimal synthetic reproduction, never a real conversation export.
