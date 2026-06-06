# Team Alignment

Date: 2026-06-05  
Audience: Internal team, product manager, engineering, design partners

## What We Have

Pedigree Discover Lite is already a working Vite, React, TypeScript application with an Express API server and Vercel function equivalents. It runs locally, supports build and test commands, and has focused tests for CSV import, parsing, company profile safety, agent manifest generation, Hermes manifest output, and brand logos.

The current product can create a company workspace from a People CSV. The importer expects `name`, `email`, `title`, and `manager_email`, accepts useful aliases, carries department, team, location, known tools, and notes when present, deduplicates emails, validates manager references, guards against reporting cycles, and creates an initial "needs discovery" row for every person.

The app has lightweight sign-in and workspace persistence. Workspaces save to localStorage by default, with optional Supabase persistence for workspace snapshots and uploaded company-context documents when Supabase environment variables and migrations are configured.

The workspace experience includes a spreadsheet view, a React Flow org map, a drawer/profile surface, an agents tab, onboarding tour mechanics, and workspace-level metrics for people loaded, mapped people, responsibilities, delegatable tasks, ready candidates, and generated agents.

Responsibility discovery is implemented as scoped mapping sessions. The wizard recommends leadership, department, individual role, or clarification sessions based on a person's reporting position and status. Users choose scope, review participants, paste text, record audio in-browser, upload audio, or insert a demo session generated from the actual selected people.

Org Sync is implemented as a discovery refresh loop. Users paste a recent Fireflies transcript or meeting notes, Pedigree parses it, computes a changeset for new responsibilities, new tasks, and ownership shifts, and then merges only approved deltas. Existing mappings and generated agents are preserved rather than overwritten.

Company context is a first-class object. The company profile screen can parse notes and an optional public HTTPS URL into operational context, with server-side URL safety checks for private/local address ranges. It can also store text-based context files into segregation-of-duties, policy, and knowledge buckets.

Agent creation is anchored to a specific person, responsibility, and delegatable task. The builder generates a Pedigree Standard manifest and system prompt with human owner, authority ceiling, allowed tasks, approval-required tasks, blocked tasks, escalation rules, input/output contract, lifecycle class, tool permissions, MCP recommendations, memory policy, audit events, failure modes, test prompts, and company context.

The manifest screen exports practical artifacts: prompt text, manifest JSON, Hermes manifest JSON, Hermes Markdown, and a deployment package ZIP containing `system-prompt.txt`, `manifest.json`, `hermes-manifest.json`, `hermes-agent.md`, and `SETUP.md`.

## What We Need

We need a crisp product boundary for the next release.

The current codebase supports a useful CSV-to-agent-manifest product and points toward a larger enterprise fleet vision. Stakeholders need agreement that the immediate product is Pedigree Discover Lite: a discovery, governance, manifest, and export system. The enterprise fleet story is real, but it is not fully shipped.

The biggest gaps:

- No production-grade auth or RBAC.
- No true multi-tenant admin model.
- No live HRIS, identity, or document connectors.
- No real Saviant, Okta, or Microsoft Entra integration.
- No live agent execution.
- No runtime-native Hermes profile distribution tarball or repo package.
- No fleet orchestrator.
- No OpenShell policy generator.
- No MCP/shared-state bus.
- No cost dashboard.
- No production audit pipeline.
- No automated redeploy path after Org Sync.

We also need hard separation between evidence and inference. The deterministic parser is valuable for demos and offline use, but it can infer role-based responsibilities when transcript evidence is thin. For enterprise trust, the review UI should make provenance, confidence, transcript evidence, and human approval status more visible.

## The Product Vision

Pedigree should be the control plane that turns human accountability into governed AI agents.

The product starts with the org chart because authority, ownership, and escalation paths already exist there. It maps responsibilities because tasks must be delegated from a human owner, not invented by a model. It compiles agents that inherit a bounded slice of a human owner's responsibility instead of starting from an isolated prompt.

The simplest stakeholder framing:

> Pedigree maps who owns what, identifies which work is safe to delegate, and produces governed agent packages that a runtime can execute without exceeding human authority.

The core chain should stay consistent:

```text
Company context -> People CSV -> Org map -> Mapping sessions -> Responsibilities -> Tasks -> Workflow enrichment -> Delegation decision -> Agent manifest -> Runtime package
```

## Bare-Bones MVP

The bare-bones MVP should prove one complete design-partner workflow without requiring live enterprise integrations.

A business user can:

1. Create a company workspace.
2. Add company context.
3. Upload a People CSV.
4. See an org map.
5. Run a leadership or department mapping session.
6. Review responsibilities and tasks.
7. Enrich one underspecified task into an editable governed workflow.
8. Choose one safe delegatable task.
9. Generate a governed agent manifest.
10. Export a package a technical operator can install or configure elsewhere.

## Full Product Vision

The full product should become a system of record for agent intent and governance.

Long-term capabilities:

- Persistent company profile and org map.
- Continuous Org Sync from transcripts, meetings, HRIS, identity, and knowledge systems.
- Workflow Catalog for task enrichment.
- Agent inventory across departments.
- Runtime-neutral manifest compiler.
- Runtime adapters for Hermes, OpenAI, Claude, Microsoft, and generic agent platforms.
- Fleet package export.
- Human approval gates and audit trails.
- Daily self-check automation for generated agents.
- Organization-wide context file updated by many agents and curated into living docs.
- Governance dashboards for drift, exceptions, policy violations, costs, and ROI.

## Team Operating Rules

- Do not describe future capabilities as shipped.
- Keep "authoring/export" separate from "runtime execution."
- Keep prompt instructions separate from runtime-enforced permissions.
- Keep AI-inferred content separate from evidence-backed content.
- Preserve approval-required and blocked tasks through every export.
- Treat customer transcripts and documents as sensitive by default.
- Use design partners to validate workflow, pricing, and willingness to pay before overbuilding.

## Immediate Decisions Needed

1. What is the first design-partner department?
2. Which runtime target matters first: Hermes, OpenAI, Claude, Microsoft, or generic export?
3. What minimum Workflow Catalog patterns are required for the first pilot?
4. What level of provenance must be visible in the UI before customer use?
5. What is the first paid package: workshop, pilot, SaaS subscription, or bundle?
6. Who owns final approval of pricing and external messaging?

