# Examples of logical isolation

Use these examples to guide the audit. They illustrate how one physical dependency can often serve several worktrees. Do not add SQL Server, RabbitMQ, or Azurite unless the application and dependency catalogues show that the repository uses them.

## SQL Server: one server, one database per worktree

Run one SQL Server process or container and give each worktree a unique database name derived from its stable instance name.

```text
Shared server:       127.0.0.1:1433
Primary database:    Application_main
Worktree A database: Application_feature_login_a1b2c3
Worktree B database: Application_bug_123_d4e5f6
```

Each application's connection string, migration command, seed command, backup command, restore command, and destructive database task must resolve the current worktree's database name. Guard local database operations with an allowed name pattern and a loopback-server check.

Before accepting this design, verify:

- the application does not use fixed three-part names that cross into another database
- migrations and seed journals live inside the selected database
- background jobs use the worktree connection string
- restore and drop commands cannot target another worktree or a deployed server
- any shared reference database is genuinely read-only or its shared writes are intentional

Use a separate SQL Server container only when server-level settings, logins, extensions, cross-database behavior, or destructive integration tests prevent reliable database-level isolation.

## RabbitMQ: one broker, one virtual host per worktree

RabbitMQ's isolation unit is a virtual host, commonly called a vhost. A vhost logically separates exchanges, queues, bindings, policies, and permissions while reusing the same broker process.

```text
Shared broker:       amqp://127.0.0.1:5672
Primary vhost:       /application-main
Worktree A vhost:    /application-feature-login-a1b2c3
Worktree B vhost:    /application-bug-123-d4e5f6
```

Setup must create the vhost idempotently, grant the local application user access, and place the encoded vhost in the worktree connection URI. Cleanup may delete only the current worktree's vhost.

Before accepting this design, verify:

- every publisher, consumer, scheduler, and management call selects the worktree vhost
- exchanges, queues, bindings, dead-letter resources, and policies are created inside that vhost
- no application uses node-wide cleanup or management operations
- shared users and node-wide broker settings do not create an unwanted coupling

RabbitMQ documents virtual hosts as logical groups that separate connections, exchanges, queues, bindings, permissions, and related resources. They are logical rather than physical resource isolation: <https://www.rabbitmq.com/docs/vhosts>.

Use a separate RabbitMQ container only when tests change broker-wide configuration, require different plugins or versions, depend on node failure, or otherwise require physical isolation.

## Azurite: choose the correct isolation boundary

Azurite emulates Blob, Queue, and Table services. Blob containers are application resources, but their names do not have to be unique across worktrees when isolation happens at the storage-account or emulator-instance level.

Audit and choose one of these patterns.

### Pattern A: shared emulator and account, unique resource names

```text
Shared Blob endpoint:     http://127.0.0.1:10000/devstoreaccount1
Worktree A containers:    folder1-feature-login-a1b2c3
                          folder2-feature-login-a1b2c3
Worktree B containers:    folder1-bug-123-d4e5f6
                          folder2-bug-123-d4e5f6
```

This is light on containers and memory, but every mutable Blob container, Queue queue, and Table table name must be configurable and worktree-specific. Account-wide enumeration or cleanup can still cross worktree boundaries.

### Pattern B: shared emulator, separate emulated account per worktree

```text
Shared Blob service:      http://127.0.0.1:10000
Worktree A account:       featurelogina1b2c3
Worktree B account:       bug123d4e5f6
Container names in both:  folder1, folder2
```

This keeps the application's existing container names. Each worktree receives an account-specific connection string and key. Setup must provision or configure the accounts and must account for how changes to `AZURITE_ACCOUNTS` affect the shared Azurite process.

### Pattern C: separate Azurite instance per worktree

```text
Worktree A Blob endpoint: http://127.0.0.1:21000/devstoreaccount1
Worktree B Blob endpoint: http://127.0.0.1:22000/devstoreaccount1
Container names in both:  folder1, folder2
Data locations:           separate volume or host path per worktree
```

This also keeps fixed container names. Each worktree needs unique Blob, Queue, and Table ports, a unique Compose project or service identity, and a separate data volume or path. Cleanup must target only the current worktree's instance.

The official Azurite documentation shows that request paths contain both an account name and a resource path. It also supports multiple custom emulated accounts through `AZURITE_ACCOUNTS`: <https://github.com/Azure/Azurite/blob/main/README.md>.

Before choosing a pattern, verify:

- which of Blob, Queue, and Table services the application actually uses
- whether the application requires fixed container, queue, or table names
- whether setup can configure separate emulated accounts without disrupting other worktrees
- whether any job or test performs account-wide enumeration or deletion
- whether independent startup options, failure behavior, or data reset require a separate process
- the port, memory, disk, startup, and cleanup cost of separate instances

Do not generate unique container names merely because Azurite has containers. First identify whether this repository isolates by resource name, storage account, or emulator instance.

## Example generated values

Choose names from the actual consumers. A linked worktree's `mise.local.toml` for a repository using several of the dependencies above might contain:

```toml
[env]
APP_INSTANCE = "feature-login-a1b2c3"                     # generate
APP_DATABASE_NAME = "Application_feature_login_a1b2c3"    # generate
APP_RABBITMQ_VHOST = "/application-feature-login-a1b2c3"  # generate

# A dependency that requires one container per worktree.
APP_DIRECTUS_PORT = "18055"                                     # generate
APP_DIRECTUS_DATABASE = "directus_feature_login_a1b2c3"         # generate
APP_DIRECTUS_COMPOSE_PROJECT = "application-feature-login-a1b2c3"  # generate

# Azurite, Pattern A: shared account, isolated by resource name.
APP_BLOB_CONTAINER_1 = "folder1-feature-login-a1b2c3"     # generate
APP_BLOB_CONTAINER_2 = "folder2-feature-login-a1b2c3"     # generate
```

With Azurite Pattern B, the blob lines would instead be `APP_AZURITE_ACCOUNT = "featurelogina1b2c3"` with the fixed container names `folder1` and `folder2`. Emit one pattern, never both. These variable names are illustrative. Generate only variables that the repository's discovered applications consume.

## Directus: separate application container per worktree

Some dependencies do not expose a logical namespace that lets one running instance serve several isolated worktrees. Directus is an example. A Directus instance is configured for one database connection, one public URL, one set of extensions, and one storage and cache configuration. Directus also does not support using separate PostgreSQL schemas as independent projects.

When several worktrees must use Directus concurrently, run one Directus container per worktree:

```text
Shared database server:       127.0.0.1:5432

Worktree A Directus URL:      http://127.0.0.1:18055
Worktree A database:          directus_feature_login_a1b2c3
Worktree A Compose project:   application-feature-login-a1b2c3

Worktree B Directus URL:      http://127.0.0.1:28055
Worktree B database:          directus_bug_123_d4e5f6
Worktree B Compose project:   application-bug-123-d4e5f6
```

The Directus containers may reuse the same image and database server. Each container must receive its own effective configuration, host port, database, public URL, persistent upload location, and any cache namespace or cache instance required to prevent cross-worktree state.

This is required isolation when one running dependency instance cannot safely host multiple worktree contexts. It is not the preferred default because it adds containers, ports, memory, startup time, persistent state, and cleanup work. Correct isolation takes priority over container reuse.

Before accepting this design, verify:

- one Directus instance cannot switch safely between the discovered worktree databases or projects
- each worktree database is created, migrated, and bootstrapped independently
- `PUBLIC_URL` and authentication callback URLs use the worktree host port
- uploads, extensions, and generated snapshots cannot overwrite another worktree's files
- Redis or another cache is either separate or uses a proven worktree-specific key namespace
- realtime connections and webhooks point to the correct worktree
- container and volume names derive from stable worktree identity
- `deps:down` removes or stops only the current worktree's Directus resources

The official Directus deployment examples configure each Directus service with a single `DB_DATABASE`, `PUBLIC_URL`, storage mount, cache connection, and secret: <https://github.com/directus/docs/blob/main/content/self-hosting/3.deploying.md>. Directus also documents that it does not support multiple database schemas: <https://github.com/directus/docs/blob/main/content/self-hosting/2.requirements.md>.

Apply the same decision to any other dependency whose process is bound to one project configuration. Name the unsupported isolation mechanism and show the evidence. Do not force reuse merely to reduce the container count.
