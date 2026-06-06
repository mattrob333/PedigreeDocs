# Roadmap and Operating Plan

Date: 2026-06-05  
Status: Planning draft

## Roadmap Principle

Pedigree should grow from a narrow, credible workflow into the enterprise agent governance system of record.

Do not skip the middle. The product must earn trust by proving one complete path:

```text
Real company context -> Real responsibility -> Real delegatable task -> Real workflow blueprint -> Real governed package
```

## Phase 1: Design-Partner Ready

Goal:

Prove one department can move from discovery to governed agent package.

Key work:

- Polish workspace and onboarding.
- Improve provenance visibility.
- Add review status to parsed responsibilities and tasks.
- Add seed Workflow Catalog patterns.
- Include workflow enrichment in manifest and prompt.
- Make export package status clear.
- Prepare workshop templates and one-pager.

Exit criteria:

- One design partner can complete a department workshop.
- Team can produce 1 to 2 governed agent packages.
- Product, technical, and governance reviewers can explain the output.
- Buyer can discuss pilot pricing.

## Phase 2: Pilot Platform

Goal:

Support multiple workflows and a repeatable pilot.

Key work:

- Agent inventory.
- More workflow patterns.
- Better Org Sync review.
- Fireflies transcript ingestion.
- Prompt evaluation tests.
- Audit schema.
- Runtime package improvements.
- First Hermes profile distribution export.
- First technical design for deploying a Hermes agent inside a secure sandbox such as NVIDIA OpenShell.
- Pilot reporting.

Exit criteria:

- One customer can map multiple workflows.
- Agent packages are comparable across a department.
- Org Sync can update context through reviewed changesets.
- Technical team can test a runtime package.
- Technical team can explain which controls are enforced by Pedigree, which are enforced by the runtime, and which are still manual review.

## Phase 3: Department Platform

Goal:

Move from workshop output to ongoing department governance.

Key work:

- RBAC.
- Multi-workspace management.
- Review workflows.
- Catalog administration.
- Daily self-check package generation.
- Shared org context inbox.
- Export history.
- Governance dashboard.
- Cost and usage planning.
- Secure runtime package prototype for Hermes plus OpenShell-style policy.
- Microsoft Scout readiness review for Microsoft-first customers.

Exit criteria:

- Customer can maintain an agent inventory over time.
- Multiple reviewers can approve changes.
- Agents have lifecycle states.
- Context updates are reviewed and traceable.
- At least one exported package can be evaluated against a secure runtime policy model.

## Phase 4: Enterprise Control Plane

Goal:

Become the system of record for agent intent, ownership, governance, and lifecycle.

Key work:

- SSO and enterprise identity.
- HRIS/identity/document connectors.
- Runtime telemetry ingestion.
- Fleet orchestration concepts.
- Policy adapters.
- Hermes agents deployed inside secure runtimes such as NVIDIA OpenShell or equivalent enterprise sandboxes.
- Microsoft Scout-style deployment pathway for customers standardizing on Microsoft 365 and Entra-governed agents.
- Compliance reporting.
- ROI dashboards.
- Partner implementation model.

Exit criteria:

- Multiple departments use Pedigree.
- Governance team reviews agent changes.
- Runtime telemetry connects back to manifests.
- Pedigree becomes the customer's agent governance inventory.
- Pedigree can support both open-runtime deployments and Microsoft-native agent pathways without changing the core manifest model.

## Runtime Roadmap Vision

Pedigree should prepare for a market where agents are no longer just prompts in a chat window. They are always-on workers with identity, memory, schedules, tools, credentials, and access to private company context.

Two deployment paths matter:

### Hermes in a Secure Runtime

Hermes is a strong fit for Pedigree's open-runtime path because it supports skills, memory, sessions, scheduled jobs, gateways, and agent behavior that can improve over time. The important next step is not just exporting a Hermes-flavored Markdown file. The important next step is packaging a Hermes agent so it can run inside a secure environment such as NVIDIA OpenShell or an equivalent sandbox.

Why it matters:

- Enterprise buyers will not trust prompt-only controls.
- Sandboxes can enforce network, filesystem, provider, and credential policy.
- Credentials can be brokered so the agent never directly sees sensitive tokens.
- Runtime traces can support debugging, audit, and compliance.
- Learned skills, memory, and scheduled jobs need to persist safely across rebuilds.

Pedigree's role:

- Generate the manifest and prompt.
- Generate Hermes package files.
- Generate or recommend sandbox policy.
- Preserve approval-required and blocked actions in both the agent and runtime policy.
- Ingest runtime telemetry back into the agent lifecycle record.

### Microsoft Scout-Style Agents

Microsoft Scout is a signal that major enterprise platforms are moving toward always-on agents that operate with their own governed identity, Microsoft 365 context, organization policy, approvals, and background coordination.

Why it matters:

- Many enterprise customers already standardize on Microsoft 365, Entra, Intune, Purview, Teams, Outlook, OneDrive, and SharePoint.
- A Microsoft-native path may become the default deployment environment for companies that want agents inside their existing identity and compliance stack.
- Pedigree should be ready to translate its manifest into a Microsoft-first deployment package when the platform surface is mature enough.

Pedigree's role:

- Stay runtime-neutral in the core manifest.
- Track which manifest fields map to Scout-style identity, approvals, policies, context sources, and background tasks.
- Avoid depending on Scout as the only runtime path.
- Treat Scout as market validation for Pedigree's core thesis: agents need governed identity, permissions, approvals, and durable context.

## Operating Cadence

### Weekly

- Product review.
- Design-partner feedback review.
- Workflow catalog review.
- Prompt/manifest quality review.

### Biweekly

- Demo complete flows.
- Review open risks.
- Update docs.
- Decide which assumptions were validated or invalidated.

### Monthly

- Review market feedback.
- Review pricing conversations.
- Update GTM collateral.
- Review roadmap priority.

## Product Metrics

- Time to first mapped department.
- Time to first approved agent candidate.
- Time to first export package.
- Number of responsibilities mapped.
- Number of tasks classified.
- Number of workflow enrichments accepted.
- Number of manifests approved.
- Number of exported packages reviewed by technical teams.

## Business Metrics

- Discovery calls booked.
- Workshops sold.
- Workshop-to-pilot conversion.
- Pilot-to-platform conversion.
- Average workshop price.
- Expansion departments per customer.
- Customer willingness to pay for governance and ongoing sync.

## Risk Register

| Risk | Why It Matters | Mitigation |
| --- | --- | --- |
| Overclaiming runtime readiness | Damages trust | Label authoring/export vs runtime execution clearly |
| Too broad ICP | Weak sales motion | Start with one department and one workshop offer |
| Workflow catalog too generic | Weak manifest quality | Validate patterns with real customer workflows |
| Security concerns block pilots | Slows adoption | Use scoped, reviewed, low-risk first workflows |
| Big platforms absorb category | Strategic risk | Own cross-runtime accountability and living context |
| Customers see it as consulting only | Limits SaaS value | Turn workshop workflow into repeatable product surfaces |
| Runtime landscape shifts quickly | Could make one adapter obsolete | Keep manifest runtime-neutral and support both open-runtime and Microsoft-native paths |
| Secure runtime policy is not ready | Weakens enterprise trust | Build Hermes/OpenShell-style policy packaging as a roadmap item, not an afterthought |
