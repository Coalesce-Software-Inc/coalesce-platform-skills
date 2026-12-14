<!-- coalesce-node-managed: true -->

# coa CLI Reference

Pass `-d <repo>` (the repo root, where `data.yml`, `locations.yml`, and `nodes/` live) on every workspace command.

## describe: built-in docs (read-only)

- Topics: `coa describe` (overview), `concepts`, `sql-format`, `selectors`, `node-types`, `workflow`, `structure`.
- `coa describe schema <type>`: `node`, `nodeType`, `job`, `subgraph`, `locations`, `environment`, `macro`, `workspace`, `data`.
- `coa describe schemas` lists every workspace file type.
- `coa describe command <name>`: `create`, `run`, `validate`, and so on.

These are static manuals, not listings. `coa describe node-types` documents the node type format; it does not list the types this workspace has. Read `nodeTypes/` and `.coa/cache/packages/*/nodeTypes/` for that.

## The loop commands

- `coa validate -d <repo>` (`--json` for machine output). Schema checks on every YAML file plus 15 offline graph scanners (broken refs, missing types, duplicate names, bad storage locations). No warehouse and no profile needed. `--include` scopes the scanners only; schema validation always covers all files. The scanners need a `workspace.yml` to map locations. Without one they report "setup failed" and you get schema validation only; `coa doctor --fix` bootstraps the file (ask first). Validate never runs SQL, so it cannot catch a misspelled or wrong-case column or a function the warehouse does not have.
- `coa create -d <repo> --include "{ NODE }" --dry-run --verbose` renders the DDL. Check the column list is populated.
- `coa run -d <repo> --include "{ NODE }" --dry-run --verbose` renders the DML. Empty output on a V1 `.yml` node means its `operation.config` is missing the type's defaults. A `.sql` node has no config to fix, because a `fileVersion: 2` type declares options as annotations and has no `config` block: check the node's `@nodeType` and annotations instead.
- `coa create -d <repo> --list-nodes` (or `coa run ... --list-nodes`) lists nodes and ids.
- `coa sources list -d <repo>` lists warehouse tables per location; `coa sources add -d <repo>` scaffolds Source nodes from them.

The Cloud Operations commands (`coa plan`, `deploy`, `refresh`, `rerun`, `cancel`, `runs`, `environments`, …) drive the cloud plan/deploy process, are not part of the local loop, and always need explicit approval. See coalesce-deploy.

## Selectors (`--include` / `--exclude`)

Case-insensitive, with minimatch globs. Quote the selector and escape inner quotes: `--include "{ location: \"STG\" }"`.

- `{ NAME }`, `{ name: "X" }`, `{ location: "STG" }`, `{ nodeType: "Work" }`, `{ subgraph: "G" }`, `{ nodeID: "123" }`, `{ * }`
- Globs: `{ name: "STG_*" }`, `{ name: "?RDERS" }`, `{ location: "S*" }`
- OR with `||` or `OR`. AND with `,`, a space, or `AND`: `{ name: "ORDERS", location: "SRC" }`.
- `{ NODE }+` is the node and everything downstream (blast radius).
- `+{ NODE }` is the node and everything upstream.

## init: bootstrap a workspace (ask first)

`coa init -d <dir>` writes `~/.coa/config` (token, environmentID, warehouse credentials), scaffolds `data.yml`, `locations.yml`, `workspace.yml`, and `.gitignore`, declares the base node types package (when the registry can't serve it, it writes the built-in node types to `nodeTypes/` instead; on a `tdbc-*` platform, 7.57 and later write nothing and leave only Source, while older builds wrote the built-ins, and before 7.56 always did so on ClickHouse), optionally hydrates packages, and verifies with doctor. Phases already satisfied are skipped silently. Always pass `--non-interactive` plus per-field flags (`--token`, `--environmentID`, `--snowflakeAccount`, …) so it fails fast instead of prompting. `--skip-install`, `--skip-doctor`, and `--force` exist. `--srcDatabase` / `--srcSchema` / `--targetDatabase` / `--targetSchema` set the location mappings it writes to `workspace.yml`.

By default init also creates or links a cloud project and records it as `projectID` in `data.yml`. `--project-id <id>` links an existing project; `--no-project` skips the cloud step. Init does not check that the target database or schema exists.

Without `--profile`, init writes into the profile the workspace already resolves to. With `--profile <name>` it writes that section and binds the workspace to it. The binding is written after the credential phases, so a failed init leaves no new binding, but it can leave a half-written profile (the token is stored before the warehouse is tested). `coa init --profile <name>` is also how you rewrite an existing profile's credentials, because `coa profile create` refuses an existing name.

## doctor: diagnose config, auth, warehouse

`coa doctor -d <dir> [--profile <p>]` checks the project files, cloud auth, connection credentials, and live warehouse connectivity (`--json` available). It changes nothing but does call the cloud and warehouse with your token. `--fix` bootstraps a missing `workspace.yml` and updates `.gitignore`; that is a shared-config change, so ask first.

The header line reports the profile in force and what selected it: `coa <version> | platform: snowflake | profile: prod (workspace.yml)`. `Issues found — see above` prints for any warning, including a missing gitignore entry, and doctor exits 0 either way. Read the individual checks.

## install: hydrate packages

`coa install -d <dir> [--profile <p>]` downloads the packages declared under `packages/` into `.coa/cache/` so `create` and `run` can render their node types. Run it after init and after pulling a repo that uses packages. It fetches and caches, and may fill an empty `config.packageVariables` in `packages/<alias>.yml` with the release's default configuration; it is still safe without asking. With nothing declared it prints "No packages to install." Package types appear as a read-only tree at `.coa/cache/packages/<alias>/nodeTypes/<Name>-<id>/`; never edit it.

## profile: manage `~/.coa/config`

Every section of `~/.coa/config` is a profile. Manage them with `coa profile` and never hand-edit the ini. Every subcommand takes the global `--config <path>` and `--json`.

- `list [-d <dir>]`: each section with its platform and whether it has cloud credentials, plus which profile a command in `-d` would use and why. Rows show a section's own fields, so one that inherits from `[default]` shows `-`.
- `show <name>`: the section's fields and the effective profile (layered over `[default]`), secrets redacted.
- `use <name> [-d <dir>]`: bind the workspace by writing `profile: <name>` to its `workspace.yml`.
- `unset [-d <dir>]`: remove the binding.
- `create <name> <per-field flags>`: runs a live connection test and writes the section only if it passes. Warehouse half only. Refuses an existing name.
- `set-cloud <name> --token <t> [--domain <d>] [--environmentID <id>]`: writes the cloud half and leaves the rest alone. Domain precedence: `--domain`, the section's stored domain, `[default]`'s, then the built-in default. A token-only call never repoints an existing domain.
- `delete <name> [-d <dir>]`: refuses `default`. Appends the section to `<config>.backup` first, then clears the binding in `-d` only. Other workspaces bound to it are left dangling.
- `rename <old> <new> [-d <dir>]`: refuses `default`. Rewrites the binding in `-d` only, writes no backup, and does not rewrite a `[default] profile=<old>` key.

`create`, `set-cloud`, and `init` accept `--non-interactive`; use it so a missing value fails instead of prompting. `create` and `init` then abort with `Required value missing in --non-interactive mode: <field>`, and `set-cloud` with `A token is required. Pass --token, or drop --non-interactive to be prompted for it.` Profile names may contain letters, digits, `-`, `_`, spaces, `@`, and parentheses. Refused: `.`, `;`, `#`, `]`, line breaks, leading or trailing spaces, and the empty name.

```
coa profile create dbx --non-interactive --platformKind Databricks \
  --databricksHost <h> --databricksPath <p> --databricksToken <t>
coa profile create bq --non-interactive --platformKind BigQuery \
  --bigQueryServiceAccountKey ./key.json
coa profile create ch --non-interactive --platformKind tdbc-clickhouse \
  --platformAuthType user-password --platformHost <h> --platformPort 8443 \
  --platformUsername <u> --platformPassword <p>
coa profile set-cloud dbx --non-interactive --token <t> --environmentID 42
coa profile use dbx -d ./my-workspace
```

### Which profile a command uses

Highest precedence first:

1. `--profile <name>` on the command.
2. The workspace binding (`profile:` in `workspace.yml`).
3. The config's `[default] profile=` key.
4. `default`.

Only commands that act on a workspace directory read the binding: `run`, `create`, `sources`, `install`, `serve`, `doctor`, `init`, `auth warehouse login`, and `coa profile`. Cloud Operations commands do not, so pass `--profile` on those. `coa validate` reads no profile.

### Platform check

`coa profile use` and `coa init` refuse a profile whose platform disagrees with the workspace:

- No `data.yml`: any platform.
- `data.yml` with no recognized `platformKind`: counts as Snowflake. The recognized kinds are `snowflake`, `databricks`, `bigquery`, `fabric`, and the `tdbc-*` kinds (`tdbc-clickhouse`, `tdbc-fabric`); an unregistered `tdbc-*` name is an error, not Snowflake.
- `data.yml` naming a platform: that platform only.

A profile's platform is its `platformKind`, else the one implied by its `snowflakeAuthType` / `databricksAuthType` / `bigQueryAuthType` field, read from the effective profile. Only those three fields count: a section holding just `snowflakeAccount` has no platform. A `tdbc-*` profile always names its platform in `platformKind`. `coa init` never rewrites a platform already recorded in `data.yml`. The error reads `Profile "dbx" is for databricks, but this is a snowflake workspace.` It appears at bind time from `use`/`init` and at load time from `run`/`create`. Binding a profile with no warehouse credentials succeeds with a warning; local execution fails until they exist.

### Credentials

Supported: Snowflake (`Basic`, `KeyPair`, `OAuth`), Databricks (`Token`, `OAuthM2M`), BigQuery (`ServiceAccount`, `ApplicationDefault`), ClickHouse (`user-password`). `coa init` and `coa profile create` share one set of per-field flags: `--platformKind <Snowflake|Databricks|BigQuery|tdbc-clickhouse>` plus that platform's flags. The `tdbc-*` platforms take the exact kind (`ClickHouse` is rejected) and the generic `--platformAuthType`, `--platformHost`, `--platformPort`, `--platformUsername`, `--platformPassword` flags. See the platform reference for its fields. Snowflake OAuth stores only the auth type in the profile (plus the optional `--snowflakeOAuthClientID` / `--snowflakeOAuthClientSecret` / `--snowflakeOAuthRedirectUri`); the tokens come from `coa auth warehouse login -d <dir>`, a browser flow that caches them outside the config and refuses a profile whose auth type is not `OAuth`.

`workspace.yml` holds the profile binding, local location mappings, and runtime parameters, never credentials. Never put secrets in repo files.

### Failure modes

- A value of literally `true`, `false`, or `null` cannot be stored: the ini parser reads it back as a boolean or null. A write is refused whole (`Refusing to change <path>: the edit would not read back as intended`), and a hand-edited one aborts commands with `Expected profile <p> field <f> to be a string`. `coa profile list` still renders but silently omits that field.
- A binding or `[default] profile=` naming a deleted profile fails every credential-reading command (`Unable to find profile <name>`, or `profile "<name>" not found. Available: …` from doctor). Fix with `coa profile list`, then `coa profile use <name> -d <dir>` or `unset`.
- `coa plan` prompts when the repo has uncommitted changes and has no `--non-interactive`; piped, it hangs silently. Commit first or pass `--gitsha <sha>`.

## Approval gates (`coa describe workflow`)

- Without asking: `coa validate`, `coa describe`, any `--dry-run`, `coa install`, `coa doctor` without `--fix`, `coa profile list` / `show`.
- Ask first: anything that writes credentials or shared config. That covers `coa init`, `coa doctor --fix`, `coa profile create` / `set-cloud` / `delete` / `rename` / `use` / `unset`, edits to `data.yml`, `locations.yml`, `workspace.yml`, node types, jobs, macros, environments, every Cloud Operations command, and a push the user did not ask for.
