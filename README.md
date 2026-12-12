# agent-skills

Central repository for shared AI agent skills and subagents across repositories.

## Structure

- [`skills/`](skills): canonical skill definitions (`SKILL.md`).
- [`agents/`](agents): canonical subagent definitions.
- `.claude/skills`, `.claude/agents`, `.agents/skills`, `.codex/skills`: symlinks pointing to `skills/` and `agents/` so any harness opened in this repository discovers them automatically.

## Included skills

### Core discipline
- `minimal-diff`: self-check of scope and minimality before finishing a code change.
- `documentation`: routes documentation updates to the right file without duplication.
- `commit`: clean, single-purpose Conventional Commits.
- `pr`: step-by-step draft PR workflow with pre-ready independent review.

### T3 Code / multi-agent workflows (adapted from [`t3dotgg/tstack`](https://github.com/t3dotgg/tstack))
- `full-stop`: end-to-end autonomous workflow (implement → prove → review → PR → babysit CI) that stops before merging.
- `full-send`: same as `full-stop`, including autonomous merge once the merge gate passes.
- `sol-loop`: iterative review loop with a second provider model (`delegate_task` in T3 Code).
- `council`: parallel review across three models from different providers.
- `file-pr`: concise problem-first PR with verification proof.
- `babysit-pr`: monitors CI and review bots (`watch_pull_request` in T3 Code, `pr-wait` elsewhere).
- `leaving-pr-comments`: formats agent-authored PR comments.

### Subagents
- `reviewer`: independent read-only PR reviewer.

## Syncing to other repositories

Target repositories stay aligned automatically via the reusable `sync-skills.yml` workflow in [`Berack96/workflows`](https://github.com/Berack96/workflows).
