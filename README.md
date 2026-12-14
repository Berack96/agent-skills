# agent-skills

Central repository for shared AI agent skills across repositories, for Claude Code, Codex, and Antigravity (also when run by T3 Code).

## Structure

- [`AGENTS.md`](AGENTS.md): canonical instructions file, read by Codex and Antigravity; [`CLAUDE.md`](CLAUDE.md) imports it for Claude Code.
- [`skills/`](skills): canonical skill definitions (`SKILL.md`).
- `.agents/skills` → `../skills` (Codex, Antigravity) and `.claude/skills` → `../skills` (Claude Code): symlinks, so every agent finds the same skills.
- [`templates/`](templates): minimal files that keep agents away from secrets, to copy once into a repository.

## Included skills

| Skill | Trigger / Purpose |
| --- | --- |
| `code-check` | Self-check of scope and minimality on `git diff` before closing a task. |
| `docs-update` | Routes documentation updates to the right file without duplication. |
| `pr-create` | Drives a PR: branch, draft with checklist, commits, ready, CI, final review, stacked PRs. |
| `pr-watch` | Monitors PR CI and review bots (`watch_pull_request` in T3 Code, `pr-wait.py` elsewhere). |
| `pr-comment` | Formats agent-authored GitHub PR comments. |
| `pr-review` | One read-only review by a model of another provider, chosen from [`models.md`](skills/pr-review/models.md). |
| `pr-council` | Parallel review across three providers, only on request ("council"). |
| `full-stop` | Autonomous end-to-end flow (`code-check` → proof → `pr-create` → `pr-watch` → `pr-review`), stops before merge. |
| `full-send` | Same as `full-stop`, including the merge once the merge gate passes. |

To change which models review, edit [`skills/pr-review/models.md`](skills/pr-review/models.md): tiers go by model family, so a new version of a known family needs no change.

## Secret protection

No ignore file works for every agent, and only Claude Code also blocks some shell reads of these files. Copy the ones you need from [`templates/`](templates) to the repository root, merging with existing files:

| Agent | File | Notes |
| --- | --- | --- |
| Claude Code | `.claude/settings.json` (`permissions.deny`) | Enforced in every permission mode, including bypass; also covers some shell reads such as `cat`. |
| Codex | `.codex/config.toml` (permission profile) | Loaded only for trusted projects; enforced only inside the sandbox, so not with full access. |
| Antigravity | `.antigravityignore` | Gitignore syntax. |

`.env.example` stays readable on purpose, so agents can see which variables exist.

## Syncing to other repositories

Target repositories stay aligned automatically via the reusable `sync.yml` workflow in [`Berack96/workflows`](https://github.com/Berack96/workflows).
