# Agent Onboarding Playbook

Date: 2026-06-05  
Audience: Internal operators, product, implementation partners

## Operating Principle

Do not start by asking:

> What agent should we build?

Start by asking:

> Which human owns which responsibility, and which repeatable task can be safely delegated?

## Roles

| Owner | Responsibilities |
| --- | --- |
| Product Lead | Owns scope, customer promise, and final acceptance |
| Discovery Lead | Runs responsibility mapping sessions and verifies evidence |
| Data Steward | Owns CSV quality, company context, document handling, and sensitive-data decisions |
| Agent Architect | Reviews agent construction specs, manifests, prompts, and runtime fit |
| Governance Reviewer | Reviews approval gates, blocked tasks, risk levels, and compliance notes |
| QA Owner | Verifies app behavior, exports, and documentation accuracy |

## Workflow

### 1. Workspace Intake

Acceptance criteria:

- Target company or demo organization is identified.
- Intended use case is stated in one paragraph.
- Data sensitivity is classified as demo, internal, confidential, or regulated.
- The team agrees whether external AI processing is allowed.

Checkpoint:

- No CSV, transcript, or document is uploaded until sensitivity and AI-processing rules are explicit.

### 2. Company Context Setup

Acceptance criteria:

- Company profile includes what the company does, goals, current state, bottlenecks, systems, and terminology.
- Loaded context documents are assigned to the correct bucket.
- Unknowns are captured instead of invented.

Checkpoint:

- Discovery Lead confirms the context is enough to interpret responsibilities without relying only on generic role assumptions.

### 3. People CSV Validation

Acceptance criteria:

- CSV includes required columns.
- `manager_email` values resolve or are intentionally blank for top-level leaders.
- Duplicate emails are resolved.
- Departments and known tools are usable enough for mapping and recommendations.

Checkpoint:

- QA Owner loads the CSV and confirms the org map appears with expected reporting lines.

### 4. Discovery Session Planning

Acceptance criteria:

- First session starts with CEO or top-level leadership where possible.
- Next sessions are planned by department or manager scope.
- Scope participants are listed before a transcript is parsed.
- Out-of-scope mentions are flagged for later review.

Checkpoint:

- Product Lead approves the session sequence before mapping starts.

### 5. Responsibility Mapping

Acceptance criteria:

- Each mapped person has a summary, responsibilities, and task decomposition.
- Evidence snippets or notes support important responsibilities.
- Unclear ownership is marked for clarification instead of forced.
- Status moves forward only after review.

Checkpoint:

- Governance Reviewer samples mapped responsibilities and confirms ownership is not overstated.

### 6. Delegation Review

Acceptance criteria:

- Tasks are classified as delegatable, approval-required, or not delegatable.
- Approval-required tasks remain visible.
- Blocked tasks remain visible.
- Delegatable tasks are narrow enough for a bounded agent.

Checkpoint:

- Department owner confirms task classification before agent creation.

### 7. Workflow Pattern Enrichment

Acceptance criteria:

- Candidate task is matched to a workflow pattern.
- Pattern includes steps, inputs, outputs, checks, approvals, escalations, and cadence.
- Human can edit the enriched workflow.
- Enrichment provenance is recorded.

Checkpoint:

- Agent Architect approves workflow blueprint before manifest generation.

### 8. Manifest and Prompt Review

Acceptance criteria:

- Manifest includes owner, responsibility, delegated task, authority ceiling, allowed work, approval-required work, blocked work, inputs, outputs, tools, memory, audit events, failure modes, and test prompts.
- Prompt mirrors manifest boundaries.
- Prompt does not expand authority.
- Runtime limitations are stated clearly.

Checkpoint:

- Governance Reviewer confirms the exported prompt does not contradict the manifest.

### 9. Export Package Review

Acceptance criteria:

- ZIP package includes required files.
- Setup instructions are readable.
- Runtime target is clear.
- Draft vs production-ready status is clear.

Checkpoint:

- Technical operator reviews package before customer or runtime handoff.

### 10. Deployment Readiness Decision

Acceptance criteria:

- Team decides whether the package is for demo, technical review, pilot, or production deployment.
- Required missing integrations are listed.
- Risk owner is named.
- Next action is clear.

Checkpoint:

- Product Lead signs off on the final status.

## Handoff Template

Use this format when handing an agent package to a team:

```text
Agent name:
Human owner:
Department:
Parent responsibility:
Delegated task:
Business outcome:
Allowed work:
Approval-required work:
Blocked work:
Required inputs:
Expected outputs:
Workflow pattern:
Runtime target:
Review status:
Known limitations:
Next deployment step:
```

