# Workflow Catalog and Living Context

Date: 2026-06-05  
Status: Product concept and implementation direction

## Plain-Language Definition

The Workflow Catalog is Pedigree's library of reusable best-practice patterns for turning vague tasks into safe, reviewable agent workflows.

Example:

Raw task:

> Send weekly customer health report.

Workflow-enriched version:

```text
Pattern: Recurring status report
Inputs: CRM account notes, support tickets, product usage, renewal date
Steps:
1. Gather source data.
2. Identify changes since last report.
3. Flag risks and missing data.
4. Draft report.
5. Run quality checks.
6. Send to human owner for approval.
Outputs: Draft report, risk summary, missing data list
Approvals: Human owner approves before sending
Cadence: Weekly
Escalation: Missing CRM data, severe account risk, conflicting signals
```

This turns a fuzzy responsibility into a package an agent can safely follow.

## Why It Matters

Discovery sessions often produce tasks that are directionally right but operationally thin.

People say:

- "Monitor renewals."
- "Clean CRM."
- "Follow up with vendors."
- "Prepare weekly report."
- "Keep projects on track."

Those are not agent-ready. A safe agent needs sequence, inputs, outputs, approval gates, blocked actions, and quality checks.

The Workflow Catalog fills that gap.

## Initial Pattern Types

Start with patterns that appear across many departments:

- Recurring status report.
- Intake triage.
- Exception monitoring.
- Renewal or deadline monitoring.
- Draft communication.
- Data hygiene review.
- Reconciliation.
- Meeting summary and action-item follow-up.
- Policy or checklist review.
- Customer/account health synthesis.
- Vendor follow-up.
- Project risk monitoring.

## Catalog Entry Shape

Each catalog entry should include:

- Pattern name.
- Plain-language description.
- Common departments.
- Trigger type: on-demand, scheduled, event-driven, or one-shot.
- Required inputs.
- Optional inputs.
- Workflow steps.
- Output artifacts.
- Quality checks.
- Approval checkpoints.
- Escalation triggers.
- Tool classes.
- Blocked actions.
- Data sensitivity notes.
- Example prompt fragment.
- Example manifest fragment.
- Pattern confidence.
- Source or provenance.

## Standard Daily Self-Check Automation

Generated agents should eventually include a standard self-check automation when appropriate.

Default concept:

- Runs daily at midnight or another configured cadence.
- Uses a cheap or free model when possible.
- Summarizes what changed.
- Updates a local or shared context file.
- Updates a running to-do list.
- Logs blockers, stale inputs, approvals needed, and next recommended actions.

Example files:

- `agent-context.md`
- `agent-todo.md`
- `agent-status.json`
- `agent-decisions.md`

This should not be described as live runtime behavior until the target runtime supports it and the export package actually creates it.

## Organization Context Sync

Pedigree should also support organization-wide living context.

Concept:

1. Individual agents append lightweight updates to a shared context inbox.
2. A curator agent or human-reviewed process sorts updates.
3. Relevant product, strategy, technical, and operating docs are updated.
4. Changes are reviewed before publication.
5. Updated docs become new context for future agents.

Potential shared locations:

- GitHub repo.
- Google Doc.
- Notion.
- Confluence.
- Shared object store.
- Internal knowledge base.

Important rule:

> Agents can propose updates. Humans approve consequential changes.

## Fireflies and Meeting Transcript Flow

Pedigree should treat meeting transcripts as a living input stream.

Flow:

```text
Fireflies transcript
-> Context distiller
-> Decisions, tasks, risks, open questions
-> Impact mapper
-> Relevant docs, manifests, and to-do lists
-> Human review
-> Published updates
```

The product should not paste raw transcript text into canonical docs unless there is a reason. It should extract durable decisions and update only the affected artifacts.

## Governance Rules

- Workflow enrichment must be reviewable and editable.
- Pattern matching must not silently expand authority.
- Approval-required work must remain approval-required.
- Blocked work must remain blocked.
- Recurring automation must have an owner and cadence.
- Shared context updates must preserve provenance.
- High-impact updates require human review.

## Implementation Path

### Phase 1

- Add a seed catalog of common patterns.
- Match extracted tasks to patterns.
- Show proposed enrichment in review UI.
- Include enrichment in manifest and prompt.

### Phase 2

- Add pattern editing.
- Add provenance and confidence.
- Add pattern-level tests.
- Add admin-managed catalog entries.

### Phase 3

- Add scheduled self-check package generation.
- Add shared org context inbox.
- Add Fireflies transcript ingestion.
- Add doc impact mapping and publishing workflow.

