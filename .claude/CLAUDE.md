# CLAUDE.md

This repository is the single source of truth for shared skills (`skills/`) and subagents (`agents/`) synced across repositories.

## Rules

- Keep everything in **English**: repo-specific language rules live in each target repository's own `CLAUDE.md`.
- Edit canonical files only in `skills/` and `agents/`. Never replace the symlinks in `.claude/`, `.agents/`, or `.codex/` with duplicate copies.
- Keep skills self-contained and portable across Claude Code, Codex, and T3 Code.
