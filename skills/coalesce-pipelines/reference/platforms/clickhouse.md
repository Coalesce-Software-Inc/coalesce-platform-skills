<!-- coalesce-node-managed: true -->

# ClickHouse workspaces

Read this when `data.yml` has `platformKind: tdbc-clickhouse`. It overrides the Snowflake-shaped defaults elsewhere in the coalesce-\* skills. Ignore it for every other platform.

ClickHouse differs from Snowflake at almost every step, and most of the differences pass `coa validate` and both dry-runs, then fail or load wrong data only when the SQL executes. Treat a clean validate and clean dry-runs as necessary, not sufficient.

## Identity and storage

- `platformKind` is `tdbc-clickhouse`. Package IDs drop the `tdbc-` prefix: a ClickHouse package is `@coalesce/clickhouse/<name>`.
- ClickHouse has no database/schema split. A location maps to one ClickHouse database, under `database`, with no `schema` key, everywhere a mapping appears:
  - `workspace.yml`: `locations: { SRC: { database: tpch }, TARGET: { database: ANALYTICS } }`.
  - `environments/<NAME>.yml`: `mappingDefinitions: { TARGET: { database: ANALYTICS } }`.
  - `coa environments create --mappings` and `update`: `{ "TARGET": { "database": "ANALYTICS" } }`.
- This shape starts in `coa` 7.56. From then on, `create`, `run`, `plan`, `deploy` and `refresh` refuse a ClickHouse mapping that still sets `schema` (`tdbc-clickhouse locations use database only, but these set schema: ...`).
  - `coa doctor` flags the old shape in `workspace.yml` and `environments/*.yml`, and `coa doctor --fix` moves the value to `database` where the right value is clear (ask first: it edits shared config). Where `database` and `schema` hold different values, `--fix` leaves the location alone; ask the user which database it should be.
  - The cloud Environment's own mappings need the same move, with `coa environments update` (ask first). Nodes already deployed stay where they are.
  - `coa` 7.55 and older expect the old shape, `database: ""` with the ClickHouse database in `schema`. If `coa --version` is older than 7.56, tell the user to upgrade rather than writing either shape by hand.
- **The target database must already exist, and nothing in `coa` tells you when it doesn't.** `coa init` and `coa doctor` pass and `coa sources list` shows the target with `0` tables, whether the database is empty or missing. The first sign is `coa create` failing with `Database <NAME> does not exist`. So before the first `coa create` into a new target, ask the user to confirm the database exists, and if it doesn't, to run `CREATE DATABASE <NAME>` (or have an admin do it). `coa` has no command that runs ad-hoc SQL, so do not try to create it through a node. The same applies to the database an Environment maps to before a deploy.

## Connection

- A profile has `platformKind=tdbc-clickhouse`, `platformAuthType=user-password` (the only supported type), `platformHost`, `platformPort` (8443 for ClickHouse Cloud), `platformUsername`, `platformPassword`. Create it with the generic flags: `coa profile create <name> --non-interactive --platformKind tdbc-clickhouse --platformAuthType user-password --platformHost <h> --platformPort 8443 --platformUsername <u> --platformPassword <p>`. `--platformKind ClickHouse` and `clickhouse` are rejected, with an error that lists only Snowflake, Databricks and BigQuery.
- `coa init` takes the same `--platform*` flags plus `--srcDatabase` / `--targetDatabase` for the location databases. It still accepts `--srcSchema` / `--targetSchema` as the database flags, with a warning.
- ClickHouse Cloud services idle out. The first call after a pause can take over a minute while the service wakes, and both `coa` (including `coa init`, `doctor`, `sources`, `create`, `run`) and Coalesce Desktop give up after 30 s with `no response from <host>:8443 within connectTimeoutMs (30000 ms)`. Retry once before treating it as a credentials or network problem. A failed `coa init` writes no credentials, so rerunning it is safe.

## Names are case-sensitive

- `coa sources add` imports tables and columns exactly as ClickHouse stores them, usually lowercase: `nodes/SRC-customer.yml`, column `c_custkey`.
- Write source column references exactly as the Source `.yml` spells them. `"C_CUSTKEY"`, `C_CUSTKEY` and `c_custkey` are three different names; only the one that matches works. A wrong case passes validate and both dry-runs, then fails at run with `Unknown expression identifier C_CUSTKEY ... Maybe you meant: ['c_custkey']`.
- `ref()` must match the node's name and case: `{{ ref("SRC", "customer") }}`, not `"CUSTOMER"`. A wrong case shows as `warning[namedDependencyUnresolved]`, and the create dry-run renders `Nullable(UNKNOWN)` column types while still reporting `passed`.
- Aliases keep the case you write. New node and column names may follow the repo's UPPER_SNAKE_CASE convention; downstream nodes must then use that case too.
- Coalesce Desktop's **Validate Select** runs the SELECT against ClickHouse and catches case errors. The CLI has no equivalent, so read the Source file instead of guessing.

## SQL dialect

Write ClickHouse SQL, not Snowflake SQL. Snowflake-only functions pass validate and both dry-runs, then fail at execution.

- `if(cond, a, b)`, not `IFF`. Check any function you are not sure of against the ClickHouse function reference.
- **There is no `MERGE`.** It is a syntax error. See "Upserts and history" for what to do instead, and explain that to the user rather than writing MERGE.
- Put `UNION` / `UNION ALL` inside a CTE; at the top level the node parser can misread the clauses after it.
- `LEFT JOIN` does not produce NULL for unmatched rows by default: ClickHouse returns the type's default (`0`, `''`, `1970-01-01`). Handle it deliberately and say which you chose. On the built-in types (`sqlStage`, `Stage`, and the rest) the only option is the SELECT itself. To get NULL, test the right side's join key, not the value: `if(c.c_custkey = 0, NULL, c.c_name)`. Do not use `nullIf(c.c_name, '')` or `nullIf(c.c_acctbal, 0)`: it also nulls matched rows whose real value is `''` or `0`, with no error. If the key itself can hold its type's default, select a constant `1 AS matched` on the right side in a CTE and test `if(c.matched = 1, c.c_name, NULL)`. The `joinUseNulls` runtime parameter and `@joinUseNulls` (views) exist only on the ClickHouse SQL node types package.
- `FixedString(n)` values are padded with `\0`. Use `toString()` or `trimRight()` before comparing them to other strings or exporting them.

## Node types

Which transformation types a workspace has depends on the `coa` build that ran `coa init`, so read `packages/` and `nodeTypes/` rather than assuming:

- Current builds (7.57 and later) declare the ClickHouse SQL node types package as the base package, in `packages/base-node-types.yml` (alias `base-node-types`), so its types are `base-node-types:::SQLWork` and so on. If init can't declare it (no token, a registry error, a registry without the package, or a wrong `--base-package`), it warns `... tdbc-clickhouse has no built-in transformation node types, so none were written` and writes nothing: the workspace has only Source.
- Older builds wrote the built-in types below to `nodeTypes/`: 7.56 when it couldn't declare the package, and builds before 7.56 always, with no package declared. Those workspaces keep the built-ins, unless a user has deleted some.

So a workspace may have the package, the built-ins, both, or only Source:

- **Package declared:** use its types. If `.coa/cache/packages/` is empty, run `coa install`.
- **Built-ins in `nodeTypes/`, no package:** `coa install` printing "No packages to install." is normal; do not rerun `coa init` to look for a base package. History and upserts still need the package (see "Upserts and history").
- **Only Source:** there is no transformation type to build on, and a node written anyway fails `coa validate` with `missingNodeType`. Do not author the node, and do not write or copy node types into `nodeTypes/`. Tell the user the ClickHouse SQL node types package is required, and offer to declare it: run `coa init` again with a Coalesce token in the profile, or install it with coalesce-install-package. Ask first either way. In Coalesce Desktop, the user can add it from **Build Settings › Packages**.

The built-in types, where an older workspace has them:

| Type (id) | Format | What it does |
|---|---|---|
| `Stage` | V1 | TRUNCATE, then INSERT |
| `persistentStage`, `Dimension`, `Fact` | V1 | INSERT only (append), `truncateBefore: false` |
| `View` | V1 | view |
| `sqlStage` | V2 | TRUNCATE, then INSERT; the staging type for `.sql` nodes |
| `sqlView` | V2 | view |

None of the built-in types has a business key, a merge, or system columns. Their templates are the same INSERT; only the truncate default differs. `isBusinessKey`, `isChangeTracking` and the `isSystem*` flags are accepted and ignored.

**Never build an SCD2, "keeps history", or upsert node on a built-in type.** A built-in Dimension appends a full copy of the source on every run: two runs of a 25-row source leave 50 rows, with no error. History and upserts need the ClickHouse SQL node types package (below).

### Table config

ClickHouse types carry table options the Snowflake types do not:

| Config | Default | Meaning |
|---|---|---|
| `tableEngine` | `MergeTree` | the table `ENGINE` |
| `orderBy` | `tuple()` | the sort key; `tuple()` means none |
| `partitionBy` | none | the partition expression |

- V1: set them in `operation.config` along with the type's other defaults.
- The built-in V2 types (`sqlStage`, `sqlView`) list these under a `config` block and declare no `annotations:`. That is how older `coa` builds wrote them, unlike other V2 types; leave the type file as it is.
- V2 on a built-in type: set them as node-level annotations above the SELECT, `@orderBy("c_custkey")`, `@partitionBy("toYYYYMM(o_orderdate)")`, `@tableEngine("ReplacingMergeTree")`. The built-in types declare no annotations, so validate does not check the names; spell them exactly.

### Nullability

- A V2 column takes its nullability from the SELECT. A plain column keeps the upstream's type (`String`, `UInt32`); an expression is `Nullable(...)` only when it can return NULL, such as `nullIf(...)` or a function that reads a Nullable column. Older `coa` builds created every V2 column `Nullable`. Read the create dry-run DDL rather than assuming, and add `@notNull` to a key column that comes out Nullable.
- A V1 column is Nullable when `nullable: true`. Copy `nullable` from the upstream column (ClickHouse sources are usually `false`) instead of hard-coding `true`.
- On the built-in types a Nullable column cannot be in `orderBy` / `partitionBy`: create fails with `Sorting key contains nullable columns, but merge tree setting allow_nullable_key is disabled`. (The package types add `allow_nullable_key = 1` themselves.)
- `Array` and `Map` columns cannot be Nullable; mark them `@notNull` or every plan reports them as changed.
- A NULL inserted into a non-nullable column is stored as the type's default (`0`, `''`), not rejected.

## Upserts and history: the ClickHouse SQL node types package

The Marketplace package **ClickHouse Base Node Types - SQL**, Package ID `@coalesce/clickhouse/clickhouse-base-node-types-sql`, provides three V2 types:

| Type (id) | Use |
|---|---|
| `SQLWork` | staging and intermediate tables or views |
| `SQLDimension` | SCD1 and SCD2 dimensions |
| `SQLFact` | facts, with or without a business key |

Merge strategies (`@mergeStrategy("changeTracking" | "lastModified" | "allColumnMatch")`) are implemented as ClickHouse INSERTs plus either a clean-up DELETE (MergeTree) or a ReplacingMergeTree. The package's Marketplace page is the reference for every annotation: https://docs.coalesce.io/docs/marketplace/package/coalesce_clickhouse_clickhouse-base-node-types-sql

When a task needs history, an upsert, or a MERGE:

1. Look for the package's types on disk (`.coa/cache/packages/<alias>/nodeTypes/`). A current `coa init` may already have declared it as `base-node-types`; if a declaration exists but the cache is empty, run `coa install`. If no declaration exists, install the package with coalesce-install-package (ask first: it adds a file under `packages/`). This is also the fix for a workspace that has only Source (see "Node types"). It is published to the production registry; a lower environment's registry may not have it, and then the install fails with `no package contents available`. Say so rather than working around it.
2. Do not build history or upserts on a built-in type, do not copy node types into `nodeTypes/` yourself, and do not write MERGE.
3. Reference the types as `@nodeType("<alias>:::SQLDimension")` (and `:::SQLWork`, `:::SQLFact`), where `<alias>` is the package's `name` in `packages/<alias>.yml`. Read the ids off disk as usual.

Using the package:

- `SQLDimension` and `SQLFact` require a column `@id("<6 hex digits>")` on every column, unique within the node; their "Missing Column IDs" check stops the node otherwise. The coa default of "no column @id" does not apply to these two types. `SQLWork` does not need them. `@isSurrogateKey` is a declared annotation here and needs `@notNull` (and `@defaultValue("generateUUIDv4()")` for a UUID key).
- SCD2 needs `@isBusinessKey`, `@isChangeTracking` on the tracked columns (or `@lastModifiedTracking(2)`), and `@isSystemVersion`, `@isSystemCurrentFlag`, `@isSystemCreateDate`, `@isSystemUpdateDate @notNull` and `@isSystemEndDate`. Use `DateTime64(6)` for the system dates, not `DateTime`.
- The package types add `allow_nullable_key = 1` themselves when a table has a sort or partition key. On a MergeTree, `@optimize` runs `OPTIMIZE TABLE ... FINAL` after the load.
- Before the first deploy, settle with the user: the package parameter `engine` (MergeTree or ReplacingMergeTree for every Dimension and Fact; changing it later does not recreate existing tables; one node can override it with `@engine`, and `SQLWork` tables are always MergeTree), the runtime parameter `readWithFinal: true` in every environment when any table is a ReplacingMergeTree, and `joinUseNulls`, set once and the same in every environment. The runtime parameter `querySettings` sets ClickHouse query settings (memory, threads, spill to disk) for every table load; a node's own `@querySettings` is merged with it.
- Data quality tests are annotations all three types declare. Column tests: `@not_null`, `@uniqueness`, `@empty`, `@accepted_values`, `@rejected_values`, `@min_max`, `@min_value`, `@max_value`, `@freshness`, `@relative_time`; they run after the load and do not stop the run. Node-level: `@tests` (a `querySQL` that returns the failing rows, with `runOrder` Before or After and `continueOnFailure`) and `@disableTests`. Take the parameters from the type's `definition.yml`. `@accepted_values` and `@rejected_values` paste each value into the SQL verbatim, so quote strings inside the argument: `@accepted_values("'A', 'B'")`.
- Views follow only their own node's settings, never runtime parameters: use `@final`, `@joinUseNulls`, and `@querySettings` on the view node.
- A ReplacingMergeTree keeps replaced rows until a background merge. Readers outside Coalesce need `FINAL` or `SETTINGS final = 1` on their ClickHouse user.
- `@writeMode("truncateInsert")` on an SCD2 Dimension erases its history on every run. Keys deleted from the source are never expired.

## Rebuilds lose data

- `coa create` without `--dry-run` runs `CREATE OR REPLACE TABLE`: the table comes back empty. Before running it on a table that may hold data, ask the user.
- A deploy that changes a node's `orderBy`, `partitionBy`, primary key, or a key column's name or type recreates the table empty, including a Dimension's whole SCD2 history. The package shows a `Warning: Table Recreated (<reason>)` stage when this happens. Flag any such change before planning.
- Adding a `@notNull` column without `@defaultValue` to a loaded table fills existing rows with the type's default.

## Deploying

- Cloud `coa plan` / `deploy` / `refresh` for ClickHouse need the `enableTdbcPlatform` feature flag on the Coalesce organization. Without it, plan fails with `Platform 'tdbc-clickhouse' requires the 'enableTdbcPlatform' feature flag, which is not enabled for this organization`. That is an org setting; tell the user to contact Coalesce.
- `coa environments create` takes `--connectionAccount https://<host>:8443/` for ClickHouse, and `--mappings` with the ClickHouse database under `database` and no `schema`.
- A plan that fails with `locations use database only, but these set schema` means a mapping still has the pre-7.56 shape; see "Identity and storage".
