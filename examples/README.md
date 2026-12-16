# Examples: Framing Work for Data Engineering Agents

These examples are **starting points to fork and adapt**, not installable skills.

Core platform skills (`skills/`) are portable because Coalesce's file formats and `coa` CLI work the same everywhere. Workflow skills — how your team turns a rough ask into a verifiable goal, a ticket, or a build — depend on your issue tracker, catalog, governance gates, and risk tolerance. Copy the example closest to your setup into your own repo (for example `.claude/skills/`), wire in your tools, and cut whatever your agent already infers on its own.

## Lead with verifiable goals, not prescriptive specs

A common trap when teams start working with coding agents is treating them like junior contractors who need a detailed, step-by-step specification before writing a line of SQL.

In practice, **the more prescriptive you are about the *how*, the worse the agent performs** — and the more time you spend:

1. **Prescriptive specs constrain discovery.** An agent inspecting the live workspace and warehouse often finds existing tables, edge cases, or cleaner decompositions that nobody knew at plan time. Fixing the node layout or CTE structure up front can steer it into a worse answer.
2. **Planning is the expensive part.** In both token spend and human attention, reviewing a long upfront plan often costs as much as building the thing. For most day-to-day changes, it is cheaper to give the agent a **verifiable goal**, let it build end-to-end in an isolated branch or sandbox, and review the finished diff alongside proof that it passes — throwing it away and retrying if it missed.
3. **Verification *is* control.** Teams adopt specs because they want governance and predictability, not paperwork. Clear acceptance checks, isolated dev branches, and explicit approval boundaries on shared assets give you real control without micromanaging how the agent writes SQL.

### Pick the right level of ceremony

Not every task needs the same workflow. Match the upfront structure to the blast radius:

- **Everyday / bite-sized changes:** State the goal and how you'll verify it, let the agent build in a branch/sandbox, and review the result + evidence.
- **Cross-team / discovery-heavy work:** Ground the request in your data catalog first (existing certified tables, definitions, owners, downstream consumers) so you don't duplicate assets or break metrics.
- **Ticket-driven / high-blast-radius work:** Refine the ticket up front, align on unresolved business rules and protected assets, and split multi-output asks before anyone builds.

### Label decision boundaries

When a request mixes hard constraints with suggestions, label them so the agent knows where it has room to decide:

- **Requirement:** must be true
- **Preference:** desired, with room to propose an alternative
- **Example:** illustrates the intent without fixing the exact shape
- **Open choice:** investigate the environment and recommend an approach

### Before and after

| Starting point | Verifiable goal framing |
| --- | --- |
| "Migrate the legacy `RPT_DAILY_SALES` SQL Server query into Coalesce with a staging node per source." | "**Goal:** produce `MART.RPT_DAILY_SALES` matching the legacy output row-for-row for the last 90 days (0 row-count diff, 0 value diffs on revenue and units). Choose the cleanest node layout in the workspace." |
| "Create a unified customer-activity pipeline from CRM and product-usage data, refreshed daily." | "**Goal:** daily activity fact at one row per `customer_id / event_type / event_date` for the retention dashboard. Reuse the existing customer dimension; expose customer key, event type, event timestamp, source system, and activity measure." |
| "Create a staging node for every source and split each CTE into a separate node." | "**Preference:** keep intermediate logic inspectable in the graph. Propose the decomposition; use per-source staging where it improves reuse, lineage, or testing." |
| "Validate row counts and confirm the downstream queries work." | "**Verification:** prove `customer_id / event_type / event_date` is unique, `source_system` is never null, and a representative customer produces the expected event types. Run the retention query and attach the output." |

## Lightweight starter prompt (no skill required)

If you don't want a skill at all, paste this alongside any rough request:

```markdown
Before building, inspect the workspace/catalog and summarize:
1. Goal & output contract: target asset(s), grain, keys, and required fields.
2. Reuse & impact: existing assets you will reuse or modify, and any downstream consumers affected.
3. Open choices: only business rules or ambiguities you cannot infer from the repo or data (skip implementation details you can decide yourself).
4. Verification criteria: concrete checks (parity diff, uniqueness, nulls, reconciliation, sample query) that prove the result is done.

If there are no blocking open choices and no shared/protected assets are modified, build end-to-end in a dev branch/sandbox and return the diff with the verification results. Otherwise pause for my answers first.
```

## Included examples

Pick the pattern that matches your team's workflow, copy it, and adapt it:

| Example | Level of ceremony | Best for |
| --- | --- | --- |
| [verifiable-goal](verifiable-goal/SKILL.md) | **Lightest (recommended default)** | Everyday, bite-sized work. Turns a rough request into a verifiable goal + acceptance checks, then builds and proves it end-to-end without upfront plan ceremony. |
| [catalog-grounded-request](catalog-grounded-request/SKILL.md) | **Medium (discovery-first)** | Catalog-only teams and cross-team requests. Grounds rough intent in live catalog metadata (certified tables, definitions, owners, downstream impact) and outputs a portable goal & verification brief. Works without Coalesce Transform. |
| [jira-story-refinement](jira-story-refinement/SKILL.md) | **Structured (high-control)** | Ticket-driven teams and high-blast-radius changes. Reads a vague Jira/Linear/GitHub ticket, reconciles it against the workspace/catalog, interviews the author on unresolved decision boundaries, splits multi-output asks, and writes back an agent-ready ticket. |

## Adapting an example to your team

1. **Copy, don't symlink:** place the folder in your project's `.claude/skills/` (or your agent harness's skills path) so it evolves with your team.
2. **Wire in your tools:** swap generic placeholders for your actual MCP servers or CLIs (Coalesce Catalog, Jira, Linear, Snowflake, `coa`).
3. **Keep it small:** delete rules your agent already infers reliably, and only add guardrails when the same ambiguity causes rework twice.
