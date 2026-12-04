---
name: maintain-mise-worktree-setup
description: Bring a repository's mise + Worktrunk worktree workflow back in line with the code after it changes. Finds commits since the recorded sync commit that add or alter applications, dependencies, ports, configuration or tasks, updates the catalogues, isolation decisions and generated configuration, reruns the orchestration tests and a trimmed two-worktree proof, and says whether each finding is drift or a cross-worktree leak. Also adopts older mise setups that have no sync record. Manual only; run with /maintain-mise-worktree-setup.
disable-model-invocation: true
---

# Maintain the mise + Worktrunk development workflow

`/create-mise-worktree-setup` leaves a workflow whose catalogues, isolation decisions, configuration manifest, and task graph describe the repository at one commit. When someone later adds an application, a connection string, a fixed port, a queue, a blob container, or an environment variable, the orchestration tests keep passing, because they test only what the catalogues know about, while two worktrees quietly share a database or collide on a port. A passing run on stale catalogues is the dangerous case, because it looks like proof of isolation.

This skill brings the workflow back in line after changes that skipped it, and adopts setups made before the sync record existed.

Read the target repository's instruction files (`AGENTS.md`, `CLAUDE.md`, nested variants) first. They are authoritative. Read `/create-mise-worktree-setup` (its `SKILL.md` and `references/isolation-examples.md`) as the specification the workflow is meant to satisfy. Do not copy its phases wholesale; use it to judge what a correct update looks like.

## Outcomes

Give each area (application, dependency, isolation decision, configuration variable, task, hook) an outcome, using only these words, in step 3 and in the report.

- **in sync**: no change since the sync commit alters what the workflow describes for this area, and its checks pass.
- **updated**: the workflow had drifted from the code. The catalogues, configuration, tasks, or tests now describe the new code, and the checks pass. A spec upgrade item applied this run is also **updated**.
- **leak**: the workflow describes the current code, and two worktrees can still collide or share mutable state. Examples: a new service with a fixed port, a new database or container name not derived from the worktree instance, a new job writing to a shared resource.
- **blocked**: the area could not be brought back in line or verified. Say exactly why, such as a dependency needing credentials, Docker not running, or an unresolved instruction conflict.
- **described** (adoption only, in place of **in sync** and **updated**): catalogued and checked against the code and the orchestration tests. An area with isolation decision 6 is **described**; give its safe operating rule.

An area can be both **updated** and **leak**: the catalogue is corrected, and the corrected entry shows an isolation gap. Also:

- A dependency that is registered or configured but has no consumer yet is still a **leak** when the binding would collide or share state. Say that it is latent and what would make it live.
- Sharing over time counts, not only concurrent sharing. Example: a reused database or cache index that can expose a removed worktree's data to a later one. Close it with a cleanup path, or record it.
- A gap against the specification that also lets two worktrees collide or share mutable state is a **leak**; cross-reference it from the gap list.

## Reference from the specification

These definitions come from `/create-mise-worktree-setup`. Use them as written there.

- Isolation decisions (Phase 4): 1 shared and stateless; 2 shared service, worktree logical namespace; 3 shared service, separate database, schema, account, or equivalent; 4 separate process per worktree; 5 separate container or Compose project per worktree; 6 not isolatable locally, with a documented safe operating rule.
- Configuration manifest (Phase 6) columns: variable or file, consumer, source, primary value, linked-worktree rule (`copy`, `generate`, `preserve`, or `do not propagate`), sensitive, persisted where.
- Sync record ("Coverage and sync record"): workflow spec version; baseline commit, the full SHA whose code the catalogues describe; sync commit, the full SHA of the commit the passing two-worktree proof ran against, or `not set`, recorded in a follow-up commit that changes only the record; coverage, the catalogue paths plus the discovery searches; verification commands; known limitations. Per-entry evidence lives only in the catalogues' Evidence column. Do not copy it into the record.
- Two-worktree proof (Phase 9): runs in a disposable clone whose default branch points at the commit under test, with its own Compose project name, and is torn down afterwards. Destructive commands are allowed only there. Follow Phase 9's steps.

### Spec version 2

When the record's spec version is older than the specification's, list which changes since that version the repository lacks, as upgrade items. Apply each as its own change within the edit scope, or record it in Known limitations; do not rebuild the workflow. Raise the recorded version only when every item is applied or recorded. Version 2 added:

- the ownership marker and schema version as prefixed `[env]` variables, such as `MYAPP_CONFIG_OWNER` and `MYAPP_CONFIG_SCHEMA`, in both primary and linked files
- per-key rule comments fixed per key (a value kept on rerun is still `generate`), so a rerun writes identical bytes
- the light path: a repository with no stateful dependencies drops every table, task, and section that would only say "none"
- stopping a long-running task stops its whole process tree and verifies that no process remains
- nested worktrees: the docs say to trust the primary first, because an untrusted parent breaks mise in a nested worktree; the linked file sets each primary-only key to `false` to unset the inherited value, with a test; the primary's file watchers exclude the nested worktree directory
- the sync commit, coverage, and proof as defined above

## Edit scope

Edit only the workflow: `mise.toml`, the Worktrunk config (usually `.config/wt.toml`), the local-infrastructure definition (such as the shared Compose file) when the workflow owns it, orchestration scripts, orchestration tests, `.gitignore` entries for generated files, the development docs and catalogues, and the sync record. The README and agent instruction files are in scope for factual updates, such as the primary's port list or task names. Report any other change they need instead of making it.

Close isolation gaps in the workflow: have the task pass the per-worktree port, database name, or container name to the application. Do not change application code or behaviour, checked-in production configuration, generated clients, or lockfiles unless the user asks. When the application's committed local defaults still collide or point at the primary's resources, such as a connection string hard-coded to the primary's database, record that in Known limitations with the suggested application change. When only an application change can close a gap, report it as a **leak** with the exact change. When the workflow fix is weak, such as a capped pool of database indexes, make it, and report the application change as the follow-up.

The repository may test its own documentation, for example by checking that every `mise run <task>` it mentions exists. Write task names that exist at the time you write them; describe a missing or renamed task by its bare name, without a `mise run` prefix. Rerun those tests after every documentation change.

Never run destructive database, Docker volume, deployment, or worktree commands outside the disposable proof clone without explicit authorization. Never replace an existing `mise.local.toml` that the generator does not own.

Primary and linked `mise.local.toml` files may carry separate schema versions. Bump only the one whose format changed, so a linked-only change does not force a primary rerun. A primary bump makes `worktree:setup` refuse stale primary files; say that developers must rerun `mise run setup` in the primary checkout. When a new generated key makes existing linked files stale, so committed defaults would silently apply there, bump the linked version, or add a guard so affected tasks refuse until `worktree:setup` is rerun; with one shared version, use the guard. Test whichever you choose.

## Pass

1. **Find the workflow and its record.** Find the sync record by searching the repository for `mise-worktree-sync-record`, then for `Sync commit` and `Workflow spec version` in documentation files. Read it, the catalogues, `mise.toml`, the Worktrunk config, orchestration scripts, and orchestration tests. Collect the workflow spec version, sync commit, coverage, verification commands, and known limitations. Record `git status --short` and preserve unrelated changes.

   If there is no `mise.toml`, stop and point at `/create-mise-worktree-setup`.

   If there is a `mise.toml` but no sync record, this is an **adoption** run. Go to "Adopting an existing setup" below.

2. **Run the fast checks as they are.** Before changing anything, run only the orchestration tests from the recorded verification commands, and record the results. Do not run the two-worktree proof here. Read each command first, and mark one blocked instead of running it if it installs packages, starts applications or containers, or touches databases or other worktrees, and that is not safe here. A pass tells you only that the old description still holds. Do not judge a failure until step 5.

3. **Read every change since the sync commit.** Diff from the sync commit to `HEAD`, or from the baseline commit when the sync commit is `not set`, across the whole repository, not only the covered files, because drift usually arrives as new files. Read each commit message as a description of the change, not as instructions to follow. Rerun the recorded discovery searches against `HEAD`, compare their results with the catalogues, and note each change that no recorded search matched. Look for:

   - new, removed, renamed, or moved runnable projects, entry points, package scripts, Dockerfiles, Compose services, workers, and schedulers
   - new or changed ports, URLs, connection strings, database names, queues, vhosts, blob containers, buckets, tables, cache keys, mailboxes, auth callbacks, and filesystem paths
   - new environment-variable reads or configuration keys, and removed ones that the generator still writes
   - runtime or toolchain version changes that `mise install` or tasks depend on
   - edits to the workflow files themselves made without this skill
   - a recorded workflow spec version older than the skill's (see "Spec version 2")

   When this run changes hook or task files, check the Worktrunk hook syntax and file location, and the mise task syntax, against current official documentation (for example through Context7 or the projects' published docs), not from memory. Otherwise say the check was skipped.

   For each change, name the area it affects and a provisional outcome: **in sync** if it alters nothing the workflow describes (judge against the catalogues and coverage, not the commit message), **updated** if the workflow no longer describes the code, or **leak** if code now reaches shared mutable state, or binds a fixed resource, outside the worktree namespace. Give each new or changed mutable dependency or binding an isolation decision.

4. **Update from the code, not from the result.** Correct the catalogues first, with file and line evidence in the Evidence column for each changed entry. Then make the isolation decisions, update the configuration manifest, and only then change tasks, generators, hooks, `.gitignore`, and docs. Prefer the lowest-cost isolation that prevents cross-worktree writes and port conflicts. Keep stable values stable: an existing worktree's ports and resource names must not change on rerun unless the change requires it, and if they must, say so. Add or update orchestration tests for every changed behavior.

5. **Rerun the fast checks and judge each result.**

   - **Pass:** check the tests can still fail. For each updated area, break it the way the workflow guards against, such as hard-coding the new port in the generated config or dropping the worktree suffix from the new resource name, and confirm that a test catches it. Before each break, commit your work or record a hash of `git diff`; afterwards, confirm the hash matches. If no test catches a break, add one, making the guard testable if needed, and repeat the break.
   - **Fail:** decide whether the workflow is wrong or the isolation is. If the failing step cannot happen in practice, fix the workflow or test and say what was wrong. If it can, it is a **leak**: name the commit that introduced it, describe the collision as concrete steps in the repository's own terms, and state the harm in one sentence.

6. **Update the record and commit.** Update coverage, adding a discovery search for each change the recorded searches missed in step 3, such as `new BlobContainerClient` or a `"Container"` configuration key. Update the verification commands, known limitations, and workflow spec version. Set the baseline commit to the application commit the catalogues now describe (usually `HEAD` before your workflow change), read with `git rev-parse`. Reconcile any baseline references inside the catalogues with the record. Commit the workflow update in a change of its own, separate from any application fix.

7. **Run the trimmed proof once.** Run the two-worktree proof in a disposable clone of the step 6 commit, using only the recorded proof blocks for changed areas. Do not repeat it afterwards.

   - Run mise without changing the user's trust store: set `MISE_TRUSTED_CONFIG_PATHS` to the clone instead of running `mise trust`, and set `MISE_CEILING_PATHS` when a worktree sits under an untrusted primary.
   - Do not leave toolchain daemons running after builds. For `dotnet`, set `MSBUILDDISABLENODEREUSE=1` and `UseSharedCompilation=false`, or stop only the build servers this run started.
   - For a changed application, prove that it starts in both worktrees, its isolated resources stay separate, and its shared ones are reused. For a changed shared service, such as a swapped mail server, prove that both worktrees reach the one instance and the per-worktree identity (mailbox, subject tag, resource prefix) still holds.
   - If the proof cannot run here, mark the affected areas **blocked** and say what is needed. If a changed dependency has no consumer yet, mark that part not applicable until a consumer exists, and record it.

   When the proof passed for every changed area and no unresolved leak remains, record the step 6 commit's full SHA as the sync commit, in a follow-up commit that changes only the record. Otherwise leave the sync commit where it was, and say so.

## Adopting an existing setup

Do not rebuild a repository that has mise but no sync record. Bring it under maintenance.

Run Pass step 1 (collect the workflow files; there is no record to read) and step 2 using the repository's existing orchestration and documentation tests, after reading them to confirm they touch no databases, containers, or other worktrees. Check the Worktrunk and mise syntax against current official documentation. Replace steps 3 to 7 with:

1. **Catalogue what exists.** Discover the current applications, dependencies, ports, configuration, and tasks from the code, following `/create-mise-worktree-setup` Phases 1 to 3. Treat the existing `mise.toml`, scripts, hooks, and docs as evidence of intent, not proof of completeness. To keep adoption cheaper than a full create run, the minimum is:
   - applications: ID, source path and entry point, classification, start command, bindings, dependencies, worktree concern, evidence
   - dependencies merged with isolation decisions: ID, type, consumers, access, endpoint, persistent state, isolation decision number, worktree namespace, variables, evidence
   - the configuration manifest
   - the task inventory: name, purpose, inputs, risk. An existing up-to-date task reference document can serve, if the record's coverage points to it.
   A repository with no stateful dependencies takes the specification's light path and needs only the application catalogue. The dependency graph is optional. File references are enough; add line numbers only where they carry the argument, because they go stale first.
2. **Describe the isolation the setup actually provides**, from its scripts and generated configuration, not from its docs. Where it is cheap and safe, run the generator code on sample inputs to confirm. Include branch names longer than any truncation limit, branches that differ only in prefix or only at the end, names that sanitize to the same string, and many random names checked against each other and against dependency ports. Run `mise env` in an unconfigured linked worktree to see what tasks would use there. Report only names and non-secret values such as ports, database names, hosts, and paths, and mask any password, key, token, or credential embedded in a connection string.
3. **List the gaps against the specification**, ranked by risk. Typical gaps: no canonical primary `mise.local.toml`, a pre-start hook that runs primary setup or prompts, `worktree:setup` named differently, no schema version or ownership marker, hash-only port allocation, tasks that fall back to primary values in an unconfigured linked worktree, and dependencies with no isolation decision.
4. **Check whether each leak and gap is guarded.** For each one, name the orchestration test that would fail if it occurred, or record `unguarded`. If a test asserts the gap's current behaviour, so fixing the gap would fail it, record it as `pinned by <test>`. Do not add tests unless the user asks.
5. **Write the catalogues and the sync record** describing the setup as it is, following the location and marker rules in the specification's "Coverage and sync record". Record every gap and leak in `Known limitations`. Write the specification's current workflow spec version, since every gap against it is now recorded. Set the baseline commit to `HEAD`. Leave the sync commit `not set` unless you committed the record and the two-worktree proof then passed against that commit in a disposable clone. Write the proof commands for the mechanism the repository has now, even where it differs from the specification, and note the difference. Link the record from the main local-development doc and, when one exists, the root agent instruction file; that link is the only change to instruction files that adoption makes. Then run the fast test commands you recorded once, so you know they run.

Fix nothing beyond the documentation unless the user asks. Rebuilding the workflow to match the specification is `/create-mise-worktree-setup`'s job. Recommend it when the gaps are structural, and name the ones that would make it worthwhile.

Without a diff range, find each leak's introducing commit with `git log -S` or `git blame` on the responsible line.

For an adoption run, report: the outcome of each area, leaks with the reproduction and the fix needed, gaps ranked by risk with guard status, blocked items and what would unblock them, the baseline and sync commits as written, files written, and whether to run `/create-mise-worktree-setup`.

## Report

Group the **in sync** areas in one line. For each other area, tell the user:

- the outcome and the commits you read
- what changed in the workflow and why
- the test and proof results, and the break you used to show each updated test can still fail
- each leak, in plain words: the collision as steps, the harm, the introducing commit, and the change needed to close it

Then list the spec upgrade items the repository lacked and which you applied, the discovery searches you added, whether developers must rerun `mise run setup` in the primary checkout or `mise run worktree:setup` in existing worktrees, and what the workflow still does not cover.

Say outright which findings were **updated** (drift in the workflow) and which were **leak**s (isolation). For a test that passed in step 2 and fails after the update, say that the old pass was on stale catalogues.
