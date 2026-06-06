# Technical Architecture and Governance

Date: 2026-06-05  
Audience: Engineering, product, security, implementation partners

## Current Architecture Boundary

MiniPedigree is currently an authoring and export application.

It can generate artifacts that a runtime may use, but it does not yet run a live autonomous agent fleet.

Current product surfaces:

- Frontend workspace.
- People CSV importer.
- Org map.
- Company profile and context.
- Discovery session wizard.
- Parser API with AI and deterministic fallback.
- Responsibility and task review.
- Agent candidate generation.
- Manifest and prompt export.
- Hermes-style export.
- Deployment ZIP export.
- Org Sync changeset review.

## High-Level Flow

```text
User input
-> Workspace state
-> People and org graph
-> Company context
-> Discovery session
-> Parsed responsibilities and tasks
-> Human review
-> Workflow enrichment
-> Agent construction spec
-> Manifest
-> Prompt
-> Runtime-specific exports
```

## Key Data Objects

### Person

Represents an employee or stakeholder in the org map.

Key fields:

- Name.
- Email.
- Title.
- Manager email.
- Department.
- Team.
- Location.
- Known tools.
- Notes.
- Mapping status.

### Responsibility

Represents human-owned work.

Key fields:

- Owner.
- Summary.
- Source evidence.
- Tasks.
- Review status.

### Task

Represents work inside a responsibility.

Key fields:

- Description.
- Delegation classification.
- Risk level.
- Approval requirements.
- Blocked conditions.
- Workflow pattern.

### Agent Manifest

Represents the governance contract.

Key fields:

- Agent identity.
- Human owner.
- Parent responsibility.
- Delegated task.
- Authority ceiling.
- Allowed work.
- Approval-required work.
- Blocked work.
- Inputs.
- Outputs.
- Tools.
- Memory.
- Audit events.
- Failure modes.
- Test prompts.
- Runtime target.

## Governance Principles

### Manifest Is Source of Truth

The manifest is the canonical governance object. The system prompt is a runtime-facing expression of the manifest.

### Prompt Is Not Enforcement

Prompt instructions help model behavior, but runtime enforcement must come from platform controls, tools, identity, policy, and approval workflows.

### Least Privilege

Agents should receive the narrowest useful authority.

### Human Ownership

Every agent must have a human owner. Ownership is not symbolic; it determines escalation, approval, review, and lifecycle.

### Review Before Application

Parsed responsibilities, tasks, workflow enrichments, and agent permissions should be reviewed before they become canonical.

### Preserve Blocked Work

Blocked work must stay visible through prompt, manifest, export, and future runtime packaging.

## Security and Compliance Requirements

Near-term:

- Clear data sensitivity classification.
- Server-side URL safety checks.
- No accidental deletion of uploaded context.
- No overclaiming runtime enforcement.
- Human review before manifest approval.
- Export package status labels.

MVP-plus:

- Auth and RBAC.
- Tenant isolation.
- Audit log schema.
- Approval history.
- Data retention controls.
- Model/provider disclosure.
- Secret handling.
- Admin controls for external AI processing.

Enterprise:

- SSO.
- SCIM or identity sync.
- HRIS sync.
- Policy integration.
- Runtime telemetry.
- Cost and usage dashboards.
- Governance reporting.
- Incident and exception workflows.

## Runtime Strategy

Pedigree should stay runtime-neutral at the manifest layer.

Runtime adapters can translate the manifest into:

- Hermes profile distributions.
- Hermes agents deployed inside NVIDIA OpenShell or OpenShell-like secure sandboxes.
- OpenAI agent instructions.
- Claude project/agent instructions.
- Microsoft Scout-oriented setup notes and future adapter artifacts.
- Generic agent runtime packages.
- Future policy artifacts.

This prevents lock-in and lets customers use Pedigree even if their runtime choices change.

## Secure Runtime Direction

The long-term architecture should assume that serious enterprise agents will need runtime enforcement outside the prompt.

For Hermes-style deployments, Pedigree should aim to generate packages that can run inside a secure runtime such as NVIDIA OpenShell. The target pattern is:

```text
Pedigree manifest
-> Hermes agent package
-> Secure sandbox/runtime
-> Policy-controlled network, filesystem, credentials, model/provider access
-> Trace and audit output
-> Pedigree runtime telemetry and lifecycle state
```

This matters because a prompt can instruct an agent not to access a system, but a secure runtime can actually block network destinations, broker credentials, restrict tools, and produce enforceable audit evidence.

For Microsoft-first customers, Pedigree should also track the Microsoft Scout direction. Scout-style agents point toward always-on agents with governed identity, organization policy, approval controls, Microsoft 365 context, and background coordination. Pedigree should not claim Scout integration today, but the product should be ready to export the responsibility, authority, and approval model that a Microsoft-native agent environment would need.

The strategic rule:

> Pedigree defines the agent's governed intent. The runtime enforces what the agent can actually do.

## Technical Risks

- Docs and messaging overclaim runtime readiness.
- Prompt text implies permissions the runtime cannot enforce.
- AI parsing infers responsibilities without enough evidence.
- Workflow enrichment expands authority silently.
- Agent exports lose approval-required or blocked tasks.
- Org Sync overwrites instead of proposing changes.
- Shared context sync becomes noisy without curation.
- Runtime adapters diverge and produce inconsistent authority boundaries.
- Secure sandbox policy is treated as an afterthought instead of a first-class export target.

## Engineering Priorities

1. Improve provenance and review status.
2. Make Workflow Catalog enrichment first-class.
3. Strengthen manifest/export status language.
4. Build Hermes profile distribution export.
5. Design a Hermes-in-secure-sandbox package target for NVIDIA OpenShell or OpenShell-like runtimes.
6. Add audit event schema.
7. Add RBAC and tenant foundations.
8. Add Fireflies and context ingestion.
9. Add runtime telemetry and lifecycle state.
10. Track Microsoft Scout-style deployment requirements for future Microsoft-native adapter work.
