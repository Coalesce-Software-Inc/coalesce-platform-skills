---
name: catalog-grounded-request
description: Example workflow skill (fork and adapt). Use when turning a business or analytics request into a portable, tool-agnostic goal and verification brief grounded in your data catalog (certified tables, definitions, owners, lineage, and quality checks). Works with or without Coalesce Transform.
---

# Catalog-Grounded Request

Turn a rough business request into a concrete, tool-agnostic goal and verification brief grounded in live catalog metadata. Built for analysts, PMs, and data architects working from a data catalog — or any team where discovery happens before handing work off to Coalesce Transform, SQL, dbt, or another build tool.

## Workflow

### 1. Discover what already exists
Before defining anything new, query your catalog or metadata source (for example Coalesce Catalog MCP, warehouse `INFORMATION_SCHEMA`, or internal glossary docs) to check:
- **Existing assets:** Are there certified tables, views, or metrics that already answer part or all of the request?
- **Definitions & glossary:** Are key business terms (e.g., "active customer", "net revenue", "churned") already defined? Quote the authoritative definition and flag conflicting definitions.
- **Ownership & freshness:** Who owns the candidate upstream tables, how often do they refresh, and are any deprecated or unverified?
- **Downstream impact:** If extending an existing asset, which dashboards, models, or teams depend on it?

If an existing certified asset already satisfies the request, recommend reusing it instead of specifying a new build.

### 2. Resolve only business and ownership decisions
Compare what you found in the catalog against the request. Ask short, concrete questions *only* for gaps metadata cannot settle:
- Conflicting metric definitions or unclear target grain
- Freshness and history expectations (daily vs. near-real-time, backfill window, SCD/history)
- Extending an existing shared asset (requiring owner sign-off) vs. creating a domain-specific one
- Source edge cases (late-arriving data, soft deletes, multi-currency, PII sensitivity)

Label constraints as **Requirement**, **Preference**, **Example**, or **Open choice** so the implementing engineer or agent knows where it has room to decide.

### 3. Produce a portable goal & verification brief
Output a concise Markdown brief that any engineer or coding agent can build from without repeating discovery:

```markdown
# <Short, outcome-oriented title>

## Goal & Consumer
- **Outcome:** <what decision, dashboard, or workflow this enables>
- **Consumer:** <dashboard, team, API, or downstream model>
- **Out of scope:** <what is explicitly deferred>

## Catalog Grounding
- **Authoritative sources:** <table/asset names, owners, refresh cadence>
- **Reused definitions:** <certified metrics/glossary terms referenced>
- **Existing assets to extend or avoid duplicating:** <asset names + rationale>
- **Downstream impact & approvals:** <affected consumers and owners, or "none — net-new asset">

## Output Contract
- **Target grain:** <e.g., one row per customer / day>
- **Keys & required fields:** <columns and business rules>
- **Freshness & history:** <SLA, backfill window, history needs>
- **Decision boundaries:**
  - **Requirement:** <must be true>
  - **Preference:** <desired, open to alternatives>
  - **Open choice:** <left for the implementer to investigate and propose>

## Verification & Quality Criteria
- [ ] **Structural:** <uniqueness at target grain, non-null keys, referential integrity>
- [ ] **Business rules:** <value ranges, reconciliation totals, representative entity check>
- [ ] **Ongoing monitoring (optional):** <freshness, volume, or anomaly monitors to attach after launch>
```

### 4. Sanity-check before handoff
Confirm before finishing:
- Every named table and metric was verified in the catalog (mark unverified items as **Open choice**).
- Implementation layout is left to the builder — only requirements, contracts, and verifiable criteria are fixed.
- Every acceptance check produces observable evidence.

## Customizing this example for your team

- **Connect your catalog:** name your exact Catalog MCP tools or metadata queries in Step 1.
- **Add governance fields:** if your org requires `owner`, `tier/priority`, `SLA`, or `PII classification` on every data request, add them to **Output Contract**.
- **Wire in handoff:** optionally append a step to publish the brief to Confluence, Notion, Jira, or a Git repo.
