---
name: coalesce-create-stage-node
description: Create a new Coalesce staging node from a source node — a Stage that maps every source column 1:1, with the V2 node-type preflight check and coa verification loop.
---

<!-- coalesce-node-managed: true -->

> **Prerequisite:** load `coalesce-pipelines` first if it is not already loaded in this session. This skill assumes its rules, its "Node types" section, and its core loop.

# Create a stage node

A stage node is the first hop out of a Source: it selects the source's columns unchanged so later layers build on a stable name.

## 1. Pick the staging node type

Follow "Node types" in coalesce-pipelines: list `nodeTypes/` and `.coa/cache/packages/*/nodeTypes/`, read each `definition.yml`, and find the staging-layer type. Do not assume it is called `Stage`; in the Snowflake, Databricks, and BigQuery base packages it is `Work`, and on ClickHouse it is `SQLWork` when the ClickHouse SQL package is installed, otherwise the built-in `sqlStage` (V2) or `Stage` (V1) if `nodeTypes/` holds them. Then:

- **It has `fileVersion: 2`:** write a `.sql` node (step 4). Note the type's `id`.
- **None on disk:** run `coa install -d <dir>` and look again. If there is still no staging type of either version (for example, install printed "No packages to install."), the base package isn't declared: stop and ask before running `coa init`. On ClickHouse, "No packages to install." is normal when `nodeTypes/` already holds the built-in types an older `coa init` wrote. If the workspace has no node types on disk (no `nodeTypes/` folder, which is what `coa` 7.57 and later leave on a `tdbc-*` workspace when init can't declare the SQL package), do not write the node: tell the user the SQL package is required and ask to declare it, with `coa init` and a Coalesce token or with coalesce-install-package.
- **Only a V1 staging type exists:** write the node as V1 `.yml` using "Authoring a new V1 node" in the [V1 nodes reference](../coalesce-pipelines/reference/v1-nodes.md), then go to step 5. Do not stop, do not upgrade the type, and never point a `.sql` node at it (the columns would be silently empty).

## 2. Read the source

Find the source node with `coa create -d <dir> --list-nodes` and read `nodes/<SRC_LOCATION>-<SRC_NAME>.yml` for the full column list. Use the file, not memory of what the table usually contains. If there is no Source node yet, create it with `coa sources list` / `coa sources add`. Note the exact spelling and case of the source node's `name` and of each column: the `ref()` and every column reference must match them.

## 3. Check the target name

The file is `nodes/<LOCATION>-<NAME>.sql` (or `.yml` for V1), in the location the user asked for, with an UPPER_SNAKE_CASE name.

If `nodes/<LOCATION>-<NAME>.sql` or `.yml` already exists, stop. Tell the user the node exists and what it contains. Do not overwrite it, and do not create a renamed duplicate.

## 4. Write the `.sql` node

```sql
@id("3f29c8a1-7b04-4e6d-9c2a-1d5e8f0a6b73")
@nodeType("base-node-types:::204")

SELECT
    "C_CUSTKEY"    AS "C_CUSTKEY",
    "C_NAME"       AS "C_NAME",
    "C_ADDRESS"    AS "C_ADDRESS"
FROM {{ ref("SRC", "CUSTOMER") }} CUSTOMER
```

- `@id` is a fresh UUID v4. `@nodeType` is the id from step 1, copied exactly as the type's `definition.yml` spells it (the value above is a stand-in). Both lines are bare.
- List every source column, one per line. Never `SELECT *`.
- Write each source column, and the `ref()` name, exactly as the Source file spells them. The example's uppercase names fit Snowflake. On ClickHouse, names are case-sensitive and usually lowercase, so the same stage reads:

  ```sql
  @id("3f29c8a1-7b04-4e6d-9c2a-1d5e8f0a6b73")
  @nodeType("base-node-types:::SQLWork")

  SELECT
      c_custkey AS C_CUSTKEY,
      c_name    AS C_NAME,
      c_address AS C_ADDRESS
  FROM {{ ref("SRC", "customer") }} CUSTOMER
  ```

  `base-node-types:::SQLWork` is the staging type when `coa init` declared the ClickHouse SQL package; in an older workspace with only the built-in types it is `sqlStage`. Read it off disk as in step 1. A wrong case passes validate and both dry-runs, then fails at run (`Unknown expression identifier`).
- `FROM` uses `{{ ref("LOCATION", "NAME") }}` with both arguments.
- A plain 1:1 stage needs no column annotations. On ClickHouse, a plain column keeps the source's type, but an expression can come out `Nullable`, and older `coa` builds made every V2 column `Nullable`. Check the create dry-run DDL and add `@notNull` to any key column that later nodes will sort or merge on and that comes out Nullable (see the [ClickHouse reference](../coalesce-pipelines/reference/platforms/clickhouse.md)).

## 5. Verify

1. `coa validate -d <dir>`: 0 errors and 0 warnings. If an error points at existing shared config you were not asked to touch, report it; do not edit shared config to make validate pass.
2. `coa create -d <dir> --include "{ <NAME> }" --dry-run --verbose`: the DDL lists every column with a real type. An empty column list means the type is V1 or the SELECT is not explicit; go back to step 1. A type of `UNKNOWN` (`Nullable(UNKNOWN)` on ClickHouse) means the `ref()` did not resolve; check its name and case.
3. `coa run -d <dir> --include "{ <NAME> }" --dry-run --verbose`: the DML is non-empty. What empty run SQL means depends on the format:
   - **`.sql` node:** recheck that `@nodeType` is the id of a `fileVersion: 2` type and that the node is not a view (a view has no load; it prints "no DML to preview"). A V2 type has no `config` block, so there are no config defaults to copy. Never add `config` to the type or the node, and never rewrite the node as `.yml` to get one; node options are annotations the type declares (see the [SQL format reference](../coalesce-pipelines/reference/sql-format.md)). ClickHouse's built-in `sqlStage` and `sqlView`, where a workspace has them, are the exception: older `coa` builds wrote them with a `config` block. Leave them as written.
   - **V1 `.yml` node:** `operation.config` lacks the type's defaults; copy them from the type's `nodeMetadataSpec`.

Stop after the dry-runs unless the user wants the table materialized.
