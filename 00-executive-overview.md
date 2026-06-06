# Executive Overview

Date: 2026-06-05  
Status: Internal alignment draft

## What Pedigree Is

Pedigree is a governance and onboarding layer for enterprise AI agents.

It helps a company discover which AI agents should exist, whose authority each agent inherits, which work the agent may perform, which actions require approval, and what evidence proves the agent is operating inside scope.

The current prototype, MiniPedigree, proves the first version of that workflow:

```text
People CSV -> Org map -> Responsibility mapping -> Task classification -> Agent candidate -> Manifest and prompt -> Export package
```

The bigger product vision is:

```text
Company context -> Living org map -> Workflow catalog -> Governed agent manifest -> Runtime package -> Daily sync -> Fleet governance
```

## Why This Matters

The enterprise agent market is moving quickly. Large platforms are building agents that can work across documents, tools, workflows, and background tasks. That creates a new problem: companies will need a way to govern agents before they are deployed.

Today, too many agents are created from isolated prompts. That is not enough for a serious company. Enterprise teams need to know:

- Who requested the agent.
- Which human owner is accountable.
- What responsibility the agent supports.
- Which tools and data it can access.
- Which outputs it can draft.
- Which actions require approval.
- Which actions are blocked.
- How the agent stays current as the business changes.

Pedigree turns those questions into a repeatable product workflow.

## The Wedge

Pedigree does not try to replace every agent runtime, automation platform, or enterprise assistant.

The wedge is upstream:

> Pedigree is the system that decides what an agent should be allowed to become before a runtime executes it.

That wedge is strong because most companies will have many runtimes, many assistants, many departmental workflows, and many disconnected AI experiments. They will need a neutral governance layer that maps human accountability into machine-readable agent contracts.

## What Exists Today

MiniPedigree already supports:

- People CSV import.
- Org chart and spreadsheet views.
- Company context capture.
- Scoped responsibility mapping sessions.
- Transcript parsing with AI when configured and deterministic fallback when not.
- Task classification into delegatable, approval-required, and not delegatable.
- Agent candidate creation from a specific human, responsibility, and task.
- Governed system prompt and manifest generation.
- Hermes-style manifest and Markdown export.
- Deployment ZIP export.
- Org Sync for reviewed updates from meeting notes or transcripts.
- Workflow catalog concepts and daily self-check automation concepts in the manifest strategy.

## What Is Not Built Yet

Pedigree should not be described as production enterprise-ready until these are built:

- Production auth and RBAC.
- Multi-tenant admin model.
- HRIS, identity, and document connectors.
- Runtime telemetry ingestion.
- Live deployed-agent management.
- A real fleet orchestrator.
- Runtime-native Hermes profile distribution packages.
- OpenShell or OS-level enforcement policy generation.
- Cost dashboards.
- Compliance review workflows.
- Enterprise audit pipeline.

## Strategic Direction

The long-term product should become the agent governance system of record.

Pedigree should hold:

- The responsibility map.
- The agent inventory.
- The source evidence.
- The workflow blueprints.
- The approval model.
- The runtime package history.
- The daily self-check and org-sync state.
- The audit trail of who approved what and why.

If built well, Pedigree becomes the place where business leaders, IT, security, product teams, and operators agree on the shape of the AI workforce.

## Immediate Team Priority

The next phase should prove one complete design-partner workflow:

1. Load a real org.
2. Add company context.
3. Run a focused discovery session.
4. Identify one high-value delegatable task.
5. Enrich it with a workflow pattern.
6. Generate a governed agent manifest.
7. Export a package.
8. Review the package with business, technical, and governance stakeholders.
9. Use that workflow to validate pricing, messaging, and implementation priorities.

