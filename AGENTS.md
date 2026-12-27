# AGENTS.md

Instructions for coding agents working with `aunx-skills`.

## Use these skills

`aunx-skills` hosts ten portable `SKILL.md` agent skill packs plus the `decompose` plugin (`aunx-decompose`) for Claude Code, Codex CLI, Cursor, Gemini CLI, and Antigravity.

- Install a skill via skills.sh: `npx skills add aunysillyme-dev/aunx-skills --skill decompose`
- Browse skill index and links: `llms.txt` and `README.md`
- Skills live under `skills/` and plugins live under `plugins/`.

## Contribute

### Verify changes locally

```sh
python3 scripts/check.py
python3 -m unittest discover -s tests
```

### Repository layout

- `skills/`: standalone portable `SKILL.md` skill folders
- `plugins/`: Claude Code marketplace plugins (including `plugins/aunx-decompose/`)
- `.claude-plugin/`: Claude Code plugin marketplace manifest
- `scripts/`: validation (`check.py`), packaging (`pack.py`), and artifact tests
- `tests/`: plugin test suite
- `website/`: product site deployed to `https://aunx-skills.aunysillyme.dev`

### Guidelines

- Keep `llms.txt`, `README.md`, and `.claude-plugin/` manifests synchronized when adding or updating skills.
- Keep each `SKILL.md` portable with valid YAML frontmatter (`name`, `description`).
- Never commit secrets, tokens, or local absolute home paths.
