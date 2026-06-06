# Product Requirements Document

Date: 2026-06-05  
Product: Pedigree Discover Lite  
Audience: Product manager, engineering, design partners, implementation partners  
Status: Updated PRD handoff

## 1. Executive Summary

Pedigree Discover Lite is a web application that helps a company discover where AI agents should be created, what each agent should be allowed to do, and which human is accountable for each agent.

The product starts with a people roster and turns it into:

```text
Company context -> Org map -> Human responsibilities -> Delegatable tasks -> Workflow blueprint -> Governed agent manifest -> Runtime deployment package
```

The core idea is simple:

> AI agents should not be created from random prompts. They should be created from specific responsibilities owned by specific people, with clear workflow steps, approval gates, tool permissions, and deployment instructions.

MiniPedigree already exists as a working prototype. Development partners should use the existing repo as the starting point, inspect the current code, and build forward from the current product rather than starting over.

## 2. Product Objective

Build Pedigree Discover Lite into a governed AI-agent discovery and packaging system.

The product should help a business answer:

1. Who works here, and how are they organized?
2. What responsibilities does each person own?
3. Which tasks inside those responsibilities are safe for AI assistance?
4. What is the correct workflow sequence for each task?
5. What tools, data sources, approvals, and quality checks does the workflow need?
6. What should the generated agent be allowed to do?
7. What must remain human-owned?
8. Which runtime package should be exported so the agent can run in a real environment?
9. How should the agent stay current as the organization changes?

The desired product is not just a prompt generator. It is a control-plane and packaging layer for governed AI agents.

## 3. Current Product Baseline

The current MiniPedigree prototype already includes the main product foundation:

- Upload a people CSV.
- Build an org chart from reporting lines.
- Display people in spreadsheet and org-map views.
- Capture company context.
- Run guided responsibility-mapping sessions.
- Parse transcripts into responsibilities and tasks.
- Classify tasks as delegatable, approval-required, or not delegatable.
- Create agent candidates from delegatable tasks.
- Generate a governed agent manifest and system prompt.
- Export deployment materials for several target runtimes.
- Preserve work locally, with optional Supabase support.
- Run without API keys using deterministic fallback behavior.
- Use Org Sync to process new meeting notes or transcripts as reviewed changesets.
- Include first-pass workflow enrichment and self-check concepts in generated agent artifacts.

## 4. Target Users

### Business Operator

The business operator wants to identify where AI agents can safely help the company. They need a structured process for mapping work, not a blank prompt box.

Needs:

- Understand who owns what.
- Find repeatable work.
- Separate safe automation from risky work.
- Keep humans in control.
- Export something useful for technical teams.

### Department Leader

The department leader wants better leverage without losing accountability.

Needs:

- See which responsibilities are mapped.
- Approve or reject delegation candidates.
- Understand how an agent would affect team workflows.
- Keep sensitive work blocked or approval-gated.

### Product Manager or AI Transformation Lead

The product or AI lead wants a repeatable way to turn discovery sessions into agent candidates.

Needs:

- A repeatable discovery workflow.
- A standard manifest format.
- Acceptance criteria for agent readiness.
- A way to compare candidates across teams.

### Technical Operator

The technical operator wants practical artifacts that can be wired into a runtime.

Needs:

- System prompt.
- Manifest JSON.
- Runtime-specific Markdown or JSON.
- Tool permissions.
- Inputs and outputs.
- Failure modes.
- Test prompts.
- Deployment notes.

### Governance Reviewer

The governance reviewer wants proof that agents are bounded.

Needs:

- Human owner.
- Authority ceiling.
- Allowed actions.
- Approval-required actions.
- Blocked actions.
- Audit events.
- Data handling notes.
- Review history.

## 5. Core Workflow

### Step 1: Create Workspace

User creates or opens a company workspace.

Acceptance criteria:

- Company name and basic profile can be stored.
- Workspace can be saved locally.
- Optional backend persistence can be enabled.
- Demo mode works without credentials.

### Step 2: Load People Data

User uploads a People CSV.

Required columns:

- `name`
- `email`
- `title`
- `manager_email`

Optional columns:

- `department`
- `team`
- `location`
- `known_tools`
- `notes`

Acceptance criteria:

- Required columns are validated.
- Duplicate emails are detected.
- Manager references are validated.
- Reporting cycles are prevented.
- User can inspect people in spreadsheet and org-map views.

### Step 3: Add Company Context

User adds company background, policies, goals, constraints, and context documents.

Acceptance criteria:

- Company profile can describe business model, goals, bottlenecks, systems, and terminology.
- Context can be organized into useful buckets such as policy, segregation of duties, and knowledge/goals.
- Parsed profile updates do not delete existing uploaded context.
- Unknown information is marked as unknown instead of invented.

### Step 4: Run Responsibility Mapping

User runs a scoped discovery session for a leader, department, manager group, or individual.

Acceptance criteria:

- Session scope is clear before parsing.
- Transcript or notes can be pasted.
- Audio capture/upload can be supported where available.
- AI parsing can be used when configured.
- Deterministic fallback works without API keys.
- Out-of-scope mentions are not silently applied.

### Step 5: Review Responsibilities and Tasks

User reviews the parsed responsibilities and tasks before applying them.

Acceptance criteria:

- Responsibilities are connected to a specific person.
- Tasks are connected to a parent responsibility.
- Tasks are classified as delegatable, approval-required, or not delegatable.
- User can edit or reject parsed outputs.
- Provenance and confidence should become increasingly visible before enterprise release.

### Step 6: Enrich Task With Workflow Pattern

Pedigree enriches underspecified tasks with a reusable workflow pattern.

Acceptance criteria:

- Pattern includes steps, required inputs, output artifacts, quality checks, approvals, escalation triggers, and cadence.
- Enrichment remains editable.
- Pattern source and confidence are visible.
- Human approval is required before enrichment becomes part of the manifest.

### Step 7: Generate Agent Candidate

User chooses one delegatable task and creates an agent candidate.

Acceptance criteria:

- Agent is anchored to human owner, responsibility, and task.
- Authority ceiling is explicit.
- Allowed, approval-required, and blocked work are preserved.
- Inputs, outputs, tool recommendations, memory policy, audit events, failure modes, and test prompts are generated.

### Step 8: Export Runtime Package

User exports deployment materials.

Acceptance criteria:

- System prompt can be copied or downloaded.
- Manifest JSON can be downloaded.
- Hermes-style manifest and Markdown can be downloaded.
- Deployment ZIP includes prompt, manifests, agent Markdown, and setup notes.
- Exported materials clearly state whether they are runtime-ready or draft/configuration-ready.

### Step 9: Sync Living Context

User can process later meeting notes, Fireflies transcripts, or team updates through Org Sync.

Acceptance criteria:

- New context becomes a proposed changeset.
- Existing responsibilities and agents are preserved unless changes are approved.
- Relevant docs, manifests, and to-do lists can be updated after review.
- Future runtime agents should also maintain daily self-check files and shared organizational context.

## 6. Non-Goals for Near-Term MVP

The near-term product should not claim to provide:

- Live autonomous execution.
- Full HRIS sync.
- Full identity-provider sync.
- Production-grade multi-tenant admin controls.
- Complete policy enforcement.
- OpenShell-native policy deployment.
- Live fleet orchestration.
- Real-time cost and ROI dashboards.

Those are important roadmap items, but the immediate product should win by proving discovery, governance, manifest quality, and export usefulness.

## 7. MVP Acceptance Criteria

The MVP is complete when a design partner can:

1. Upload a real people roster.
2. Add company context.
3. Run one department or leadership mapping session.
4. Review and apply responsibilities and tasks.
5. Select one safe delegatable task.
6. Enrich the task with a workflow pattern.
7. Generate a governed agent manifest and prompt.
8. Export a package.
9. Explain the package to business, technical, and governance stakeholders.
10. Identify what is required to deploy the package into a chosen runtime.

## 8. Priority Backlog

### P0

- Make provenance and review status clearer.
- Make Workflow Catalog enrichment first-class.
- Strengthen manifest wording around current vs future runtime capability.
- Preserve company context reliably across updates.
- Improve exported package clarity.
- Create a design-partner workflow from CSV to first agent package.

### P1

- Runtime-native Hermes profile distribution.
- Better Org Sync review and diffing.
- Role-based permissions inside the app.
- Audit event schema and export.
- Discovery workshop reporting.
- Agent inventory dashboard.

### P2

- HRIS and identity connectors.
- Fireflies integration for transcript ingestion.
- Agent bus or MCP server.
- Runtime telemetry ingestion.
- Fleet package export.
- OpenShell policy generation.
- Cost and ROI dashboards.

## 9. Success Metrics

Product:

- Time from People CSV to first agent candidate.
- Percentage of mapped responsibilities with clear owner and provenance.
- Percentage of agent candidates with approved workflow blueprint.
- Number of manifests exported per design partner.
- Review rejection rate and reasons.

Business:

- Design-partner conversion rate.
- Workshop-to-pilot conversion.
- Pilot-to-platform conversion.
- Number of departments expanded after first deployment.
- Willingness to pay for discovery, governance, and platform subscription.

Trust:

- Number of blocked actions that remain blocked in exports.
- Number of approval-required tasks preserved in prompts and manifests.
- Number of overclaiming issues found during governance review.
- Number of runtime-readiness claims corrected before customer handoff.

