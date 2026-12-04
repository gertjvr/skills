---
name: create-mise-worktree-setup
description: Discover a repository's applications and dependencies, then implement a repository-owned mise + Worktrunk local-development workflow so the primary checkout and multiple linked Git worktrees run concurrently with isolated ports, databases and resources. Records a sync commit for /maintain-mise-worktree-setup. Manual only; run with /create-mise-worktree-setup.
disable-model-invocation: true
---

# Create the mise + Worktrunk development workflow

Workflow spec version: 2. Record this version in the sync record (see "Coverage and sync record").

You are working in a target repository that needs a consistent local-development workflow across its primary checkout and linked Git worktrees. Discover the repository's complete local runtime, decide how concurrent worktrees can be isolated, then implement a repository-owned mise and Worktrunk workflow. Derive every target-specific detail from the repository you are inspecting. The target repository and its own instructions are authoritative.

## Workflow requirements

Implement these behaviors in the target repository:

- one root mise entry point for setup, development, dependency lifecycle, validation, and worktree configuration
- discovery of runnable applications before defining `dev:*` tasks, and of mutable dependencies before choosing an isolation mechanism
- an ignored canonical `mise.local.toml` created by primary setup, with linked-worktree files copied and generated from it
- stable worktree identity, ports, URLs, and mutable resource names
- shared infrastructure when a service supports safe logical isolation, and separate dependency containers only when one running instance cannot isolate concurrent worktrees
- a `mise run setup` that runs only in the primary checkout, at the repository root, on its configured main or default branch, and asks one question at a time
- a non-interactive `mise run worktree:setup` that creates each linked worktree's local configuration
- automated orchestration tests and a two-worktree proof

Do not begin with a predetermined list of applications, containers, ports, or mise tasks. Build those lists from the repository. Existing `mise.toml`, `.config/wt.toml`, scripts, instruction files, and documentation are candidate inputs, not proof that the inventory is complete or the isolation model is correct.

## Scale the output to what discovery finds

Discovery decides how much you build. A repository with databases, storage, queues, or containers needs every catalogue, isolation decision, and provisioning task described below. A repository with no stateful dependencies, such as one app whose only collision is its dev-server port, gets the light path:

- one application catalogue table
- port allocation for linked worktrees
- the `setup` guard, `worktree:setup`, and the pre-start hook
- the orchestration tests that apply
- a short sync record

Drop any table, column, row, task, or section that would only say "none". Give library-only, obsolete, and not-applicable entries one short row: ID, path, classification, and the reason. Keep the orchestration script as small as the catalogue allows. When the repository's instructions ask for small changes, every addition beyond the light path needs a catalogue entry that requires it.

Evidence lives in one place, the catalogues' Evidence column. The sync record points at the catalogues instead of repeating their evidence.

## Outcome

A developer runs `mise run setup` once in the primary checkout. In each linked worktree, `mise run worktree:setup` copies approved shared settings and generates the worktree's isolated settings. The worktree then runs its provisioning tasks, such as installing packages or creating its database when missing, before starting applications. The pre-start hook runs the steps that are non-interactive, idempotent, and worktree-local; the documentation lists the rest in order. Several worktrees then run concurrently.

## Target-repository constraints

Discover and follow the repository's instruction files before making changes. These may include `AGENTS.md`, `CLAUDE.md`, or nested copies that apply only to a subdirectory. When instructions conflict, apply the repository's documented precedence rules and report any unresolved conflict before implementation.

- Use a root `mise.toml` as the development entry point unless applicable repository instructions require another layout.
- Keep repository-level orchestration in mise. Put complex logic in a cross-platform scripting language the repository already supports.
- When spawning processes, use argument arrays or the language's equivalent safe API. Do not build shell command strings from variable input.
- Do not add package-manager scripts only to coordinate unrelated applications or the whole repository.
- Preserve every discovered application's existing package manager, lockfile, runtime, and version constraints.
- Do not edit generated clients, schemas, or other generated artifacts manually.
- Do not change checked-in production configuration merely to support local development. Prefer ignored local overrides and environment variables.
- Ordinary setup must not fetch deployed secrets or require credentials for cloud or production systems.
- Never read, print, or copy secret values (passwords, keys, tokens, credentials embedded in connection strings) into your output, notes, catalogues, or generated docs. Record a secret by its name and where it is read. Mask it when command output would show it.
- Do not run destructive database, Docker volume, deployment, or worktree commands without explicit authorization. The exception is the disposable proof environment you create in Phase 9, which you may tear down.

## Phase 1: establish the baseline

Before editing anything:

1. Find and read all applicable repository instruction files, including nested variants, plus all local-development documentation.
2. Record `git status --short` and preserve unrelated changes.
3. Run `mise tasks` if the current configuration permits it.
4. Inventory the existing mise tasks, scripts, Compose services, hooks, generated files, and ignored files.
5. Run the narrow existing orchestration tests to establish whether the baseline passes.
6. Check recent history for earlier development-workflow changes and understand their intent.
7. List existing linked worktrees (`git worktree list`) and their local configuration. A migration must keep their instance names, ports, and resources, or existing databases and containers become orphaned. When the repository already has a worktree scheme, such as branch-based identity or a `worktree:configure` task, carry each existing worktree's values into its new file as `preserve` values, apply the new identity scheme only to worktrees without values, and keep the old task name as an alias of `worktree:setup`.

Write a short baseline report in the task design document. Separate existing behavior, documented behavior, and behavior you have personally verified.

## Phase 2: discover and catalogue runnable applications

Search the repository rather than relying on folder names. Inspect applicable files such as:

- solution, workspace, and project files
- package manifests and lockfiles such as `package.json`, `*.csproj`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `pom.xml`, and Gradle files
- application entry points, startup files, executable project settings, and launch profiles
- package scripts and development-server configuration
- Dockerfiles, Compose files, dev-container definitions, and container entry points
- scheduled-job or worker entry points
- migration and seed runners
- API specifications, generated-client workflows, and other code generation
- test projects and end-to-end harnesses
- CI/CD definitions for build and startup commands
- README files and developer documentation

Classify each discovered project as one of:

- long-running application
- on-demand worker or scheduled job
- setup, migration, or seed tool
- code-generation tool
- test application or harness
- library only
- obsolete or not part of the supported local workflow

Do not treat every project as an application. Prove that a project is runnable from an entry point, SDK type, package script, container command, pipeline command, or documentation.

Create an application catalogue with these columns:

- ID: stable short name for task and variable naming
- Source: project directory and entry point
- Classification
- Runtime and version
- Start command: the exact current command, if one exists
- Bindings: ports, protocols, hostnames, paths, or sockets
- Inputs: environment variables, config files, secrets (by name and source only, never by value), command arguments
- Dependencies and side effects: databases, storage, other applications, external APIs, mail, telemetry, generated files, filesystem state
- Lifecycle: what must be ready first, and child processes or resources that need cleanup
- Worktree concern: what can collide or leak between worktrees, and the isolation decision for each binding
- Evidence: file and line references

End this phase with a clear answer to: "Which applications must `mise run dev` start, and which runnable components must remain explicit opt-in tasks?"

## Phase 3: discover and catalogue dependencies

For every runnable component, trace its dependencies from code and configuration. Search for:

- connection strings and database context registration
- localhost URLs and fixed ports
- storage SDK clients and resource names
- SMTP clients and mail settings
- logging and telemetry sinks
- authentication issuers, audiences, callback URLs, and client IDs
- HTTP clients calling another repository application
- filesystem paths, backup directories, temp directories, and generated outputs
- caches, package stores, build directories, and watch-process state
- Docker service names, networks, volumes, and Compose project names
- environment-variable reads and configuration binding

Include build-time and setup-time dependencies, not only runtime services.

Create a dependency catalogue with these columns, then add the isolation columns from Phase 4:

- ID
- Type: database, blob storage, queue, mail, telemetry, external API, filesystem, toolchain, or application
- Consumers: every application or tool that uses it
- Access: read-only, append-only, or mutable
- Endpoint: host, port, path, or resource identifier
- Persistent state and existing namespacing
- Collision mode: how two worktrees can interfere
- Health check: how setup can prove readiness
- Data sensitivity: whether logs, backups, or generated config may contain sensitive data
- Evidence: file and line references

When there are dependencies, produce a dependency graph of applications, tools, and mutable dependencies. Mermaid is acceptable, but the catalogue remains authoritative.

## Phase 4: decide the worktree isolation model

Make one explicit decision for every dependency and every application binding. Use one of these classifications:

1. Shared and stateless.
2. Shared physical service with a worktree-specific logical namespace.
3. Shared physical service with a separate database, schema, account, or equivalent boundary.
4. Separate process per worktree.
5. Separate container or Compose project per worktree.
6. Not isolatable locally. Document the limitation and a safe operating rule.

Before deciding on SQL Server, RabbitMQ, Azurite, Directus, or any other dependency whose process is bound to one project configuration, read [references/isolation-examples.md](references/isolation-examples.md). It shows how one physical dependency can often serve several worktrees, when a separate container per worktree is required, and the values a resulting `mise.local.toml` might hold. Apply only the examples for dependencies the catalogues show the repository uses.

Prefer the lowest-cost option that prevents cross-worktree writes and port conflicts:

1. Share read-only or stateless services.
2. Add a worktree resource prefix or resource name.
3. Allocate a separate database or schema in the shared service.
4. Use a separate dependency instance only when the service has no reliable logical boundary.

Do not assume that one shared container means shared application data. Do not assume unique ports provide data isolation.

Audit these isolation dimensions for every component:

- listening ports
- database names and migration journals
- blob containers, buckets, queues, and tables
- Docker networks, project names, service names, and volumes
- telemetry application or environment identity
- mailboxes and email subject or header identification
- authentication issuer, audience, redirects, and certificates
- generated files and watched source files
- backup and restore targets
- caches and temporary directories
- scheduler locks, job state, and side effects

Add these columns to the dependency catalogue for every mutable dependency: decision (1 to 6), shared physical resource, worktree namespace, variables required, cleanup, and rationale.

For each separate-container decision, explain why database, schema, resource-name, prefix, or account-level isolation is insufficient. Estimate the ports, memory, disk, startup time, and cleanup burden added per worktree.

### Port allocation

The primary checkout keeps its established ports. They are fixed: if one is occupied, report the occupying process and do not move it. Linked worktrees get stable, deterministic ports. The design must:

- derive preferred ports from stable worktree identity
- validate port ranges and prevent duplicate ports within one worktree
- detect collisions with other worktrees' recorded ports (list worktrees with `git worktree list --porcelain`, then read each one's `mise.local.toml`) and with live listeners
- select and persist a fallback when a linked worktree's preferred port is taken
- keep values stable across setup reruns
- print the effective URLs through a read-only mise task

Do not use a hash alone and call it collision-free.

### Worktree identity

Discover the primary checkout and linked-worktree state through Git metadata, not directory naming conventions. Derive identity from metadata that survives a branch rename, such as the worktree's admin directory name (the basename of `git rev-parse --git-dir` in a linked worktree), not the branch name.

Define a sanitized `instance` value that can safely participate in database, storage, telemetry, Compose, and filesystem names. If one sanitization rule cannot meet every dependency's restrictions, derive dependency-specific names from the stable instance. When the readable part must be shortened, shorten it before appending the uniqueness suffix, so truncation never removes the suffix.

## Phase 5: derive the mise task model

Design the task inventory only after the catalogues are complete. For each task, record: name, purpose (one concrete responsibility), consumers (humans, hooks, or other tasks), mise dependencies and readiness assumptions, inputs, outputs, whether it is idempotent and why, whether it may prompt, risk (read-only, local write, destructive, shared impact, or long-running), and how to verify it.

Derive tasks for these capabilities when the catalogues show they are needed:

- install or restore each toolchain's packages
- start, inspect, and stop local infrastructure
- prepare the primary checkout and any shared local dependencies
- configure a linked worktree from the prepared primary checkout
- run each long-running application independently
- run the normal application set together
- run workers or schedulers explicitly
- display effective URLs and resource identities
- create, migrate, seed, back up, restore, and drop local databases
- update and check generated clients or other generated code
- run focused checks and the complete repository check

Use a coherent naming convention such as:

```text
setup
worktree:setup
packages:install
deps:up
deps:status
deps:down
dev
dev:<application-id>
urls
db:<operation>
generate:<artifact>
check:<area>
check
```

This is a naming starting point, not a requirement to create unused tasks. Preserve compatible existing aliases where they have users.

Produce a task dependency graph before implementation. Check for accidental behavior such as a read-only task starting containers, a validation task restoring a database, or every app task reinstalling all dependencies.

## Phase 6: design configuration generation

Build the configuration schema from the catalogues, not from a fixed variable list. For every value an application or dependency needs, record a configuration manifest entry with:

- variable or file, and its consumer
- source: committed default, derived from worktree identity, allocated after a collision check, generated and persisted, supplied by the developer, or forbidden from ordinary setup because it needs a deployed secret
- primary value
- linked-worktree rule: `copy`, `generate`, `preserve`, or `do not propagate`
- whether it is sensitive, and where it is persisted

Do not copy a primary port, database name, storage namespace, Compose identity, callback URL, or other collision-prone value merely because it appears in the primary `mise.local.toml`.

### Primary setup

`mise run setup` owns primary-checkout setup. Before changing anything, it verifies that it runs from the primary repository root on the configured main or default branch (see "Default branch" under pitfalls). Otherwise it stops and prints the resolved primary path, the expected branch, and the command to run there.

Primary setup creates `<primary-repository-root>/mise.local.toml`, the canonical local configuration and the required source for every linked worktree. It holds the ownership marker, schema version, checkout role and identity, and the interview answers. It does not repeat committed `mise.toml` defaults. Setup validates the content before writing and writes atomically, so a partial file is never treated as prepared configuration.

Put the ownership marker and schema version in `[env]` as prefixed variables, such as `MYAPP_CONFIG_OWNER` and `MYAPP_CONFIG_SCHEMA`. mise rejects unknown top-level tables, and a comment cannot be read back through the TOML parser. Linked files carry the same two variables with their own owner value.

### Linked-worktree setup

`mise run worktree:setup` owns linked-worktree configuration and writes configuration only. It locates the primary checkout through Git metadata, reads the primary `mise.local.toml`, and writes the linked worktree's ignored `mise.local.toml` from:

- approved settings copied from the primary checkout
- worktree-specific values generated from stable worktree identity
- persisted worktree-specific values from an earlier run

It must be non-interactive and never read stdin. It fails without writing when the primary `mise.local.toml`:

- does not exist
- is not readable or valid TOML
- does not carry the expected ownership marker
- has an unsupported schema version
- is missing a key that `worktree:setup` copies or derives from

The failure prints the resolved primary file path and an exact recovery command such as:

```text
cd <primary-repository-root> && mise run setup
```

Do not fall back to committed defaults, prompt for the missing answers, or run primary setup on the worktree's behalf.

Run from the primary checkout, `worktree:setup` is a documented no-op that says the primary uses its prepared configuration. It never replaces the primary configuration with linked-worktree values.

A generated linked file looks like this:

```toml
# Generated by `mise run worktree:setup`. Rerun it instead of editing this file.
[env]
MYAPP_CONFIG_OWNER = "mise run worktree:setup"
MYAPP_CONFIG_SCHEMA = "1"
MYAPP_INSTANCE = "feature-login-a1b2c3"   # generate
MYAPP_WEB_PORT = "18081"                  # generate
MYAPP_MAIL_SENDER = "dev@example.test"    # copy
```

### Generation rules

- keep committed primary-checkout defaults unchanged unless evidence requires a change
- keep existing generated values on safe reruns
- write only when content changes
- write each key's manifest rule (`copy`, `generate`, or `preserve`) as a comment fixed per key. A value generated on the first run and kept on a rerun is still `generate`, so a rerun writes identical bytes
- refuse to overwrite a user-managed file (one without the ownership marker) without an explicit force option
- never write fetched deployed secrets or access tokens
- generate application-specific ignored config from the resolved mise environment when an application cannot consume mise variables directly
- document every generated file and add it to `.gitignore`

### Interactive setup interview

`mise run setup` asks about unresolved or user-selectable configuration one question at a time. Do not print a large questionnaire or require the developer to prepare an environment file first. Ask only what is genuinely user-selectable; a short interview is fine.

For each question:

1. Explain what the value controls and which discovered application or dependency consumes it.
2. Show the detected or recommended default.
3. Allow Enter to accept the default when it is safe.
4. Validate the answer immediately and repeat only that question when invalid.
5. Persist the answer in the primary `mise.local.toml`.
6. Avoid displaying or logging sensitive values.

Derive the questions from the configuration manifest. Typical questions cover an instance name override, shared versus isolated dependency mode where both are supported, database creation from a backup versus migrations, a backup file, or optional components. Do not ask for values that can be derived safely. Never ask about ports: the primary's are fixed.

On later runs, reuse valid saved answers and ask only about missing, invalid, or newly introduced settings. Provide `--reconfigure` to review all user-selectable answers.

Give every question a command-line flag or environment variable. Without a terminal on stdin, as in CI or an existing caller of a `setup` task, setup uses saved answers or safe defaults when every pending question has one. Otherwise it exits non-zero before changing anything and names the flag that answers each pending question. It never waits for input. Interactive and unattended modes call the same validation and execution code.

## Phase 7: worktree pre-start behavior

Configure the repository-supported worktree tool to prepare a linked worktree in this order:

```toml
# .config/wt.toml

[[pre-start]]
trust = "mise trust"

[[pre-start]]
install = "mise install"

[[pre-start]]
worktree_setup = "mise run worktree:setup"

# Only when the install is non-interactive, idempotent, and writes inside this worktree.
[[pre-start]]
packages = "mise run packages:install"

# Runs on every merge. Pick a check proportionate to the repository, or omit this table.
[pre-merge]
check = "mise run check"

[aliases]
dev = "mise run dev"
urls = "mise run urls"
```

Treat this as a sample. Verify the current worktree tool's supported file location and syntax. Add repository-specific aliases or a list URL only when the application catalogue justifies them.

The hook calls `mise run worktree:setup`, never `mise run setup`, and never prompts. When the primary configuration is missing, it fails and points the developer at the primary checkout. Every failure reports the failed step, the reason, whether anything changed, and the exact recovery command.

Document the primary-checkout setup separately:

```text
# Run once from the primary repository root on its main/default branch.
mise trust
mise install
mise run setup
```

Also document the equivalent manual commands for each native Git worktree, because isolation must not depend on an optional worktree manager:

```text
# Run from the linked worktree.
mise trust
mise install
mise run worktree:setup
# then each provisioning task, in the documented order
```

## Phase 8: implement safely

After writing the discovery report and proposed design, implement the smallest coherent workflow that covers the verified catalogue, as designed in Phases 5 to 7. In addition:

- shared dependencies use one authoritative local-infrastructure definition and stable identity
- when the target uses Compose, shared services use an intentional shared project identity rather than the current directory name, overridable so the Phase 9 proof can use its own
- per-worktree dependency instances have deterministic process, project, port, data, and volume names plus an explicit cleanup path
- health checks gate consumers that require ready dependencies
- database commands, when present, target only the current local development database
- destructive tasks require confirmation
- stopping shared dependencies warns that other worktrees will be interrupted
- backups, when supported, live in one documented location and are never overwritten silently

Preserve normal application startup behavior. Do not add special application modes solely to work around orchestration unless the application cannot otherwise start reliably.

## Implementation decisions and pitfalls

Earlier runs of this skill had to guess at these. Apply them unless the repository's evidence says otherwise.

- **Default branch.** Resolve it from `git symbolic-ref refs/remotes/origin/HEAD`, not `init.defaultBranch` or a hardcoded name. If there is no remote HEAD, the script stops and prints `git remote set-head origin --auto` as the recovery command.
- **Guard before anything runs.** mise runs a task's `depends` before the task itself. `setup` and `worktree:setup` must not list side-effecting tasks in `depends`. Run the guard first, then invoke provisioning steps explicitly.
- **Provisioning.** Starting shared dependencies, installing packages, and creating or restoring a database live in separate idempotent tasks, each safe to run alone. `setup` calls them after its guard. A linked worktree runs them after `worktree:setup`, from the hook when they qualify (Phase 7) and otherwise as documented steps.
- **Unconfigured linked worktrees.** Tasks that touch databases, containers, or ports refuse to run in a linked worktree whose `mise.local.toml` has not been generated, instead of falling back to primary values.
- **Nested worktrees.** Worktrees may live beside the primary checkout (Worktrunk's default) or inside it, such as `<primary>/.worktrees/<name>` with `.worktrees/` in `.gitignore`. Support whichever layout the repository or developer uses, and do not move existing worktrees. Nesting has side effects to handle: mise loads `mise.toml` and `mise.local.toml` from parent directories, so a nested worktree inherits the primary's local values and sees the primary's tasks. If the parent `mise.toml` is untrusted, every mise command in the nested worktree fails, so trust the primary first. The linked file must set every key it does not copy; set a primary-only key to `false` in `[env]` to unset the inherited value. Add a test that guards this. Exclude the nested worktree directory from the primary's file watchers (Metro, `dotnet watch`, Vite, and similar), or they crawl the nested worktrees.
- **Stopping long-running tasks.** Stop the whole process tree, not only the direct child: send SIGINT to the process group, wait, then escalate to SIGTERM and SIGKILL. Some hosts ignore or misread a single signal. `dotnet watch`, for example, treats SIGTERM as the app exiting and keeps waiting, and does not forward signals to the app it hosts. Verify that no process remains after a stop.
- **Validating TOML.** Use a TOML parser the repository already has. If it has none, a documented strict subset parser that covers exactly what the generator writes is acceptable.
- **Cleanup.** Every per-worktree resource, including databases, blob containers, queues, vhosts, and instances, needs a cleanup path scoped to the current worktree, or a recorded limitation.
- **Commit SHAs.** Read SHAs with `git rev-parse`; never write one from memory.

## Phase 9: tests and proof

Add automated tests for the discovered design. Cover every area below that applies; for one that does not, say why in one line.

- application and task documentation staying in sync
- primary and linked-worktree detection
- stable instance and resource-name generation
- port validation, collision handling, linked-worktree fallback, and rerun stability
- generated configuration completeness and per-key rule comments
- refusal to overwrite user-managed local config
- correct shared or per-worktree Compose targeting
- command argument and environment propagation for every runnable component
- database target guards
- worktree hook command order
- the one-question-at-a-time flow, validation, persisted answers, and the no-terminal path
- `setup` refusing to mutate a linked worktree or a non-default branch
- primary `mise.local.toml` creation, ownership marker, schema version, validation, and atomic write
- `worktree:setup` failing without writes when the primary file is missing, invalid, unmarked, outdated, or incomplete
- `worktree:setup` copying only approved settings, generating isolated values, never reading stdin, and never invoking primary setup
- idempotency (a rerun writes identical bytes) and failure reporting for both commands

Then run the two-worktree proof in a disposable clone. The workflow is not on the default branch yet, and the real primary checkout must not change. Skip steps that have nothing to act on.

1. Commit the workflow. Clone the repository into a temporary directory, run `git checkout -B <default-branch> <commit>` there, then `git remote set-head origin <default-branch>`, so the clone's default branch points at the commit under test.
2. Give the clone its own Compose project name, and its own host ports for shared services if the real primary's services are running.
3. Run `mise trust`, `mise install`, and `mise run setup` in the clone.
4. Create two linked worktrees from the clone on different branches and run the pre-start sequence in both. Confirm it does not rerun primary setup.
5. Compare their generated `mise.local.toml` files.
6. Start the normal application set in both worktrees and verify every endpoint and process.
7. Verify that resources classified as isolated cannot read or overwrite the other worktree's mutable data, and that dependencies classified as shared are reused by both.
8. Run each opt-in worker or scheduler against local seed data and verify its target resources. Record a step that needs real or production data as blocked.
9. Stop one worktree's application processes. Confirm no process from it remains and the other worktree stays healthy.
10. Exercise the documented cleanup path in one worktree without deleting the other's data.
11. Tear down: stop the clone's services, remove their volumes, remove the worktrees, and delete the clone. Destructive commands are allowed here because they target only the disposable environment.

Before handover, run the complete repository check. Report environmental failures separately from implementation failures.

If the proof or the complete check cannot run here, for example because Docker, installed packages, or authorization are missing, mark it blocked, write the exact steps into the sync record, and leave the sync commit `not set`.

## Coverage and sync record

The catalogues, isolation decisions, configuration manifest, and task graph describe the repository at one commit. When the code changes, they can go stale while every test still passes. Leave a record that lets `/maintain-mise-worktree-setup` find that drift.

Create the record at `docs/development/mise-worktree-sync.md`, or under the repository's existing documentation folder and file-naming convention when it has one. Link it from the main local-development doc and, when one exists, the root agent instruction file. Start the file with the line `<!-- mise-worktree-sync-record -->` so a search can find it at any path. It contains:

- `Workflow spec version`: the version stated at the top of this skill
- `Baseline commit`: the full commit SHA whose code the catalogues describe
- `Sync commit`: the full SHA of the commit the passing two-worktree proof ran against, or `not set`. A commit cannot contain its own SHA, so commit the workflow, run the proof against that commit, then record its SHA in a follow-up commit that changes only this record. Maintenance diffs from the sync commit when it is set, and from the baseline commit otherwise.
- `Coverage`: the paths of the catalogues, whose Evidence columns hold the per-entry sources, plus the discovery searches that would find a new entry of each kind, such as manifest globs, Compose files, connection-string keys, and environment-variable reads
- `Verification commands`: the exact commands that run the orchestration tests and the trimmed two-worktree proof
- `Known limitations`: anything classified as not isolatable locally, every known leak or gap with the test that guards it or `unguarded`, and any unresolved follow-up

If the repository tests its own documentation, for example by checking that every `mise run <task>` it mentions exists, rerun those tests after writing the catalogues and the record.

Write the record for an agent who reads it cold. Use this repository's real paths and commands, and leave no placeholders.

## Deliverables

Follow the target repository's documentation and script-directory conventions. The paths below are defaults when no convention exists.

1. the catalogues and task design in `docs/development/application-catalogue.md`, `dependency-and-isolation-catalogue.md`, and `mise-task-design.md`, or in one document when they are short
2. the root `mise.toml`
3. `.config/wt.toml` or the target repository's supported Worktrunk configuration
4. cross-platform orchestration in the repository's established script directory
5. automated orchestration tests
6. local-development, worktree, and task-reference documentation
7. `docs/development/mise-worktree-sync.md`, the coverage and sync record

The final developer handover must summarize:

- applications and dependencies discovered
- isolation decisions and rejected alternatives
- mise tasks added, changed, retained, or removed
- generated variables and files
- tests run and their results
- the two-worktree proof
- limitations or follow-up work
- the recorded sync commit

Point the developer at `/maintain-mise-worktree-setup` for bringing the workflow back in line after changes that add or alter applications, dependencies, ports, or configuration without updating it.

## Definition of done

Every runnable project and mutable local dependency is catalogued with file-based evidence, at the size discovery justifies, and the task graph follows from the catalogues. `setup` and `worktree:setup` behave as Phases 6 and 7 describe. The proof showed two worktrees running the verified application set without port collisions or unintended data sharing, reusing dependencies only where logical isolation is safe. The sync record names the commits and coverage a later maintenance run needs.
