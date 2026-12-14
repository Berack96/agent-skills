# AGENTS.md

This repository is the single source of truth for shared skills (`skills/`) and secret-protection templates (`templates/`) synced across repositories.

## Rules

- Keep everything in **English**: repo-specific language rules live in each target repository's own `AGENTS.md`.
- Edit canonical files only in `AGENTS.md`, `skills/`, and `templates/`. `CLAUDE.md` only imports `AGENTS.md`; `.agents/skills` and `.claude/skills` are symlinks to `skills/`: never replace them with copies.
- Name PR skills `pr-<action>` and other skills `<domain>-<action>` (kebab-case); `full-send` and `full-stop` keep their trigger-phrase names. Avoid overlapping skills.
- Keep skills portable across Claude Code, Codex, and Antigravity, on Linux and Windows: name a harness-specific tool only as an example next to the generic instruction, with T3 Code as the main orchestrator.
