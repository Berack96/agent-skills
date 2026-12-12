# agent-skills

Central repository for shared AI agent skills and subagents across repositories.

## Structure

- [`AGENTS.md`](AGENTS.md): canonical instructions file.
- [`skills/`](skills): canonical skill definitions (`SKILL.md`).
- [`agents/`](agents): canonical subagent definitions.
- `.claude/CLAUDE.md` → `../AGENTS.md`, `.claude/skills` → `../skills`, `.claude/agents` → `../agents`, `.agents/skills` → `../skills`, `.codex/skills` → `../skills`: symlinks so Claude Code, Codex, and T3 Code discover everything automatically without duplication.

## Included skills

| Skill | Trigger / Purpose |
| --- | --- |
| `code-minimal` | Self-check of scope and minimality on `git diff` before closing a task. |
| `docs-update` | Routes documentation updates to the right file without duplication. |
| `git-commit` | Single-purpose Conventional Commit (respecting repo language). |
| `pr-create` | Branch/PR creation: interactive draft-checklist flow or direct problem-first PR with verification proof. |
| `pr-watch` | Monitors PR CI and review bots (`watch_pull_request` in T3 Code, `pr-wait` elsewhere). |
| `pr-comment` | Formats agent-authored GitHub PR comments. |
| `review-loop` | Iterative code review loop with a second provider model (`delegate_task` in T3 Code). |
| `review-council` | Parallel code review across three models from different providers. |
| `full-stop` | Autonomous end-to-end flow (`code-minimal` → prove → `review-loop` → `pr-create` → `pr-watch`), stops before merge. |
| `full-send` | Same as `full-stop`, including autonomous merge once the merge gate passes. |

### Subagents

- `reviewer`: independent read-only PR reviewer.

## Syncing to other repositories

Target repositories stay aligned automatically via the reusable `sync-skills.yml` workflow in [`Berack96/workflows`](https://github.com/Berack96/workflows).
