# Skills

Agent skills I use in my own workflow.

## mise + Worktrunk worktree workflow

Two skills for wiring up a repository-owned [mise](https://mise.jdx.dev) + [Worktrunk](https://worktrunk.dev) local-development workflow, so the primary checkout and several linked Git worktrees can run concurrently without port collisions or sharing databases, queues, or storage.

- [`create-mise-worktree-setup`](skills/create-mise-worktree-setup/SKILL.md) discovers the repository's applications and dependencies, decides how each one is isolated per worktree, then implements `mise run setup` (primary checkout, interactive) and `mise run worktree:setup` (linked worktrees, run from a Worktrunk pre-start hook), with tests, docs, and a two-worktree proof. It leaves a sync record for the maintain skill.
- [`maintain-mise-worktree-setup`](skills/maintain-mise-worktree-setup/SKILL.md) brings that workflow back in line after the code changes (new apps, ports, connection strings, env vars), and reports drift versus real cross-worktree leaks. It can also adopt an older mise setup that has no sync record.

Both are manual only (`disable-model-invocation: true`). Run them with `/create-mise-worktree-setup` or `/maintain-mise-worktree-setup`.

## Install

Install with the [skills CLI](https://github.com/vercel-labs/skills). It asks which skills and which agents to install for:

```bash
npx skills add gertjvr/skills
```

Or install both skills for Claude Code in one go, for every project (`-g`):

```bash
npx skills add gertjvr/skills --skill create-mise-worktree-setup maintain-mise-worktree-setup -a claude-code -g
```

Leave out `-g` to install into the current project instead. Run `npx skills add gertjvr/skills --list` to see what's available.

### Security audit

The installer may show a **High Risk** rating from Snyk. That comes from a skills.sh audit of the first commit, run on 3 December 2026, before the fix in `dcb22f8`. Back then Snyk flagged how the skills handled secret values (W007) and commit messages (W011), and the fix addressed both.

A scan of the current skills with [Snyk Agent Scan](https://github.com/snyk/agent-scan) v0.7.2 finds one low-rated issue per skill (W013, 100/1000). It flags that the skills change local development configuration, which is their purpose. Destructive commands run only in a disposable proof clone, or after you confirm them. To check it yourself, run this with a Snyk API token set:

```bash
SNYK_TOKEN=... uvx snyk-agent-scan@latest scan ./skills --skills
```

## Background

- [Running Parallel AI Coding Agents Without Conflicts](https://blog.gertjvr.com/articles/2026/parallel-agent-workflow/)
- [Demo repository](https://github.com/gertjvr/demo-parallel-agent-workflow)

## License

[MIT](LICENSE)
