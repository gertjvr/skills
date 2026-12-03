# Skills

Agent skills I use in my own workflow.

## mise + Worktrunk worktree workflow

Two skills for wiring up a repository-owned [mise](https://mise.jdx.dev) + [Worktrunk](https://worktrunk.dev) local-development workflow, so the primary checkout and several linked Git worktrees can run concurrently without port collisions or sharing databases, queues, or storage.

- [`create-mise-worktree-setup`](skills/create-mise-worktree-setup/SKILL.md) discovers the repository's applications and dependencies, decides how each one is isolated per worktree, then implements `mise run setup` (primary checkout, interactive) and `mise run worktree:setup` (linked worktrees, run from a Worktrunk pre-start hook), with tests, docs, and a two-worktree proof. It leaves a sync record for the maintain skill.
- [`maintain-mise-worktree-setup`](skills/maintain-mise-worktree-setup/SKILL.md) brings that workflow back in line after the code changes (new apps, ports, connection strings, env vars), and reports drift versus real cross-worktree leaks. It can also adopt an older mise setup that has no sync record.

Both are manual only (`disable-model-invocation: true`). Run them with `/create-mise-worktree-setup` or `/maintain-mise-worktree-setup`.

## Install

Copy a skill's folder into your agent's skills directory. For Claude Code, that's `~/.claude/skills/` for every project, or `.claude/skills/` in one repository:

```bash
git clone https://github.com/gertjvr/skills.git
cp -r skills/skills/create-mise-worktree-setup skills/skills/maintain-mise-worktree-setup ~/.claude/skills/
```

## Background

- [Running Parallel AI Coding Agents Without Conflicts](https://blog.gertjvr.com/articles/2026/parallel-agent-workflow/)
- [Demo repository](https://github.com/gertjvr/demo-parallel-agent-workflow)
