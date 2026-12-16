---
name: verifiable-goal
description: Example workflow skill (fork and adapt). Use for everyday data engineering work — turns a rough request into a tight goal and satisfiable verification criteria, then builds and proves it end-to-end in an isolated branch or sandbox without heavy upfront planning ceremony.
---

# Verifiable Goal

Turn a rough data request into a **verifiable goal**: what the output must satisfy and how we will prove it is done. Avoid prescribing the *how* or spending a full planning cycle on work that is faster to build, verify, and review end-to-end.

## When to use this (and when to escalate)

- **Use** for bite-sized feature requests, new tables or columns, metric fixes, migrations with a reference table, or routine pipeline changes.
- **Pause for upfront review** if the change modifies a shared conformed asset with downstream consumers, depends on an unsettled business definition, or touches regulated/production-critical paths.

## Workflow

### 1. Ground the request in what exists
Inspect the workspace, warehouse schema, or catalog *before* asking the user anything:
- Find existing sources, staging nodes, or conformed dimensions/facts that already cover part of the request.
- Note any reference table or legacy query that can serve as a direct parity oracle.
- Check naming, layering, and test conventions used by neighboring assets.
- Flag mismatches between the request and the actual source data (missing columns, grain differences, fan-out joins).

### 2. Ask only blocking questions
Do not ask about implementation details you can decide reasonably yourself (staging layout, CTE structure, naming that follows repo conventions).

Ask **at most 3 short questions**, and only when a business rule or scope boundary is genuinely undecided. Propose a default for each so the user can reply with "defaults look good":

- Example: *"Should cancelled orders be excluded from `NET_REVENUE`, or included with `0` amount? (Default: exclude.)"*

If there are no blocking ambiguities and no shared/protected assets are modified, **do not pause** — state your assumptions briefly in the goal block and move straight to building.

### 3. Define the goal and verification criteria (keep it under ~15 lines)

```markdown
## Goal
- **Outcome & consumer:** <what this enables and who/what reads it>
- **Target asset(s):** <table/node(s), grain, primary/business key>
- **Reuse & impact:** <existing assets reused; shared assets touched, if any>
- **Boundaries & assumptions:**
  - **Requirement:** <non-negotiable business rule>
  - **Assumption:** <default taken where the request was silent>

## Verification criteria (how we know it's done)
- [ ] <parity check against a reference table/query, if migrating or replacing>
- [ ] <grain uniqueness + non-null / referential integrity on keys>
- [ ] <business-rule invariant, reconciliation total, or representative scenario query>
```

### 4. Build, prove, and hand over evidence
- If you asked blocking questions or the change touches a shared/protected asset, wait for confirmation.
- Otherwise, build end-to-end in an isolated dev branch or sandbox and run every check in **Verification criteria**.
- Present the finished diff together with the actual verification output so the reviewer judges a working result rather than an abstract plan.

## Customizing this example for your team

- Point Step 1 and Step 4 at your repo's `CLAUDE.md` / `AGENTS.md`, validation commands (`coa validate`, `coa run`, dbt test, Quality monitors), and branch/sandbox rules.
- List **protected assets** (for example `MART.DIM_CUSTOMER` or regulated schemas) that always require explicit sign-off before editing.
