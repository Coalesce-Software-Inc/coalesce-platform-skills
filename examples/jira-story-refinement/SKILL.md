---
name: jira-story-refinement
description: Example workflow skill (fork and adapt). Use for ticket-driven or high-blast-radius workflows — reads a vague Jira/Linear/GitHub ticket, reconciles it against the workspace/catalog, interviews the author on unresolved decision boundaries, splits multi-output asks, and writes back an agent-ready ticket with verifiable acceptance criteria.
---

# Ticket Refinement for Agentic Builds

Turn an underspecified ticket into a scoped, agent-ready story with clear decision boundaries and verifiable acceptance criteria. Designed for ticket-driven teams and higher-risk or multi-part work where upfront alignment and governance checkpoints prevent costly rework.

> **Note:** This example uses Jira terminology, but the workflow is tracker-agnostic. Swap in your Jira, Linear, or GitHub Issues MCP/CLI commands when adapting it.

## Workflow

### 1. Read the ticket and linked context
- Fetch the ticket description, comments, linked epics, and any referenced docs or downstream query catalogs.
- Identify which source is authoritative if linked documents disagree.

### 2. Reconcile against the live environment
Before asking the author questions, inspect the actual workspace and/or warehouse/catalog:
- Confirm whether referenced source tables, nodes, and columns exist and match the names in the ticket.
- Check for existing conformed dimensions, staging nodes, or shared assets that should be reused rather than duplicated.
- Identify downstream consumers if the ticket modifies an existing shared asset.

Never assume a ticket's table or column names are accurate without checking.

### 3. Decide whether to split
If the ticket bundles multiple independent outputs or unrelated pipelines, recommend splitting into child tasks (typically **one target output or cohesive pipeline slice per child ticket**) so each build and review stays small and verifiable. Confirm the split with the user before creating child tickets.

### 4. Interview only on unresolved decisions
Ask concise, targeted questions for gaps you could not resolve from the repo or catalog:
- Concrete output contract (grain, keys, required fields, consumer)
- Unstated business rules, edge cases, freshness, or history expectations
- Scope boundaries (what is in vs. deferred) and protected/shared assets
- What observable evidence proves the result is right

Do not ask about internal implementation layout that the build agent can determine from the workspace — over-specifying the *how* tends to constrain better solutions the agent discovers at build time. Group your questions into a single short pass.

### 5. Draft the refined ticket
Structure the ticket around goals, boundaries, and verifiable criteria so a build agent (or engineer) can execute cleanly:

```markdown
## Goal & Consumer
- **Outcome:** <business outcome>
- **Consumer:** <dashboard, downstream model, team>
- **Authoritative references:** <links to docs/queries, noting precedence>

## Output Contract
- **Target asset(s):** <name/layer if required, grain, keys, required columns>
- **Reuse & workspace fit:** <existing nodes/tables verified in the workspace>
- **Out of scope:** <explicitly deferred work>

## Rules & Decision Boundaries
- **Requirement:** <must be true>
- **Preference:** <desired, with rationale; agent may propose an alternative>
- **Example:** <illustrates intent without fixing exact shape>
- **Open choice:** <agent should investigate and recommend>
- **Protected assets / approvals:** <anything that must not change without explicit sign-off>

## Verification Criteria (Observable Evidence)
- [ ] <parity diff against a reference table/query, if applicable>
- [ ] <grain uniqueness / null / referential checks>
- [ ] <business rule or reconciliation check>
- [ ] <representative scenario or downstream query run with results attached>
- [ ] <regression check on existing consumers, if modifying a shared asset>
```

### 6. Review and write back
- Show the draft ticket (and any proposed child-ticket split) to the user before writing to the tracker.
- Once approved, update the ticket (or post as a structured comment / create child tickets, per your team's convention).
- Leave a short note of any remaining **Open choices** so the implementing agent knows to surface them when it presents its build and verification results.

## Customizing this example for your team

- **Tracker integration:** specify your exact MCP tool or CLI for reading/updating tickets (e.g., Atlassian MCP, `linear`, `gh issue`) and whether to overwrite the description or append a comment.
- **Governance fields:** if your workflow gates tickets on required metadata (owner, priority, SLA, PII/sensitivity, impact radius), add those as required checks in Step 4 and Step 5.
- **Definition of split:** adjust the splitting rule in Step 3 to match how your team sizes stories.
