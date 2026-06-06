# Pedigree Docs

Date: 2026-06-05  
Status: Team handoff package  
Audience: Product, engineering, design partners, sales, marketing, and leadership

This repository is the working document set for Pedigree.

Pedigree helps companies turn human responsibilities into governed AI agents. It starts with the org chart, maps who owns what, identifies which repeatable tasks can be delegated, enriches those tasks into reviewable workflows, and exports agent manifests, prompts, and runtime packages with approval gates and traceability.

The short version:

> Every agent has a Pedigree.

## How to Use This Repo

Use these files as the source material for product planning, pitch decks, website copy, outbound campaigns, partner conversations, discovery calls, and technical planning.

Recommended reading order:

1. [00-executive-overview.md](00-executive-overview.md)
2. [01-one-pager.md](01-one-pager.md)
3. [02-product-requirements-document.md](02-product-requirements-document.md)
4. [03-team-alignment.md](03-team-alignment.md)
5. [04-market-vision.md](04-market-vision.md)
6. [05-competitive-landscape.md](05-competitive-landscape.md)
7. [06-ideal-customer-profile.md](06-ideal-customer-profile.md)
8. [07-go-to-market-strategy.md](07-go-to-market-strategy.md)
9. [08-pricing-strategy.md](08-pricing-strategy.md)
10. [09-messaging-and-positioning.md](09-messaging-and-positioning.md)
11. [10-prompt-engineering-playbook.md](10-prompt-engineering-playbook.md)
12. [11-agent-onboarding-playbook.md](11-agent-onboarding-playbook.md)
13. [12-workflow-catalog-and-living-context.md](12-workflow-catalog-and-living-context.md)
14. [13-technical-architecture-and-governance.md](13-technical-architecture-and-governance.md)
15. [14-roadmap-and-operating-plan.md](14-roadmap-and-operating-plan.md)
16. [15-discovery-questions.md](15-discovery-questions.md)
17. [16-source-notes.md](16-source-notes.md)
18. [17-ai-regulatory-and-assurance-map.md](17-ai-regulatory-and-assurance-map.md)

## Current Product Truth

The current MiniPedigree prototype is an authoring and export product. It can map people, capture company context, run responsibility discovery, classify tasks, generate governed agent manifests and prompts, and export deployment materials.

It is not yet a production enterprise runtime, fleet orchestrator, HRIS connector, identity connector, live agent execution environment, or policy enforcement layer. Those are roadmap directions.

## Core Narrative

Most AI-agent products start with a prompt, a tool list, or a runtime.

Pedigree starts with accountability:

```text
Company context
-> People and org chart
-> Human responsibilities
-> Delegatable tasks
-> Workflow blueprint
-> Governed agent manifest
-> Runtime package
-> Ongoing sync and audit
```

That ordering is the wedge. Enterprises cannot scale autonomous agents safely if nobody can answer:

- Who owns this agent?
- Which human responsibility does it inherit?
- Which actions are allowed?
- Which actions require approval?
- Which actions are blocked?
- What evidence supports the workflow?
- What happens when the company changes?

Pedigree exists to answer those questions before the agent runs.

## Suggested Team Uses

- Product: PRD, roadmap, acceptance criteria, customer validation plan.
- Engineering: architecture, governance boundaries, manifest structure, runtime roadmap.
- Sales: ICP, wedge, pricing hypothesis, elevator pitch, one-pager.
- Marketing: messaging, category language, website copy, outbound themes.
- Customer discovery: discovery questions and workshop structure.
- Prompt and agent builders: prompt engineering playbook, workflow catalog, onboarding playbook.
- Security/compliance: AI regulatory and assurance map, SOC planning, enterprise control priorities.

## Review Notes

Market, pricing, and competitive strategy are working hypotheses. They are written as decision-ready starting points, not final board-approved positioning.

The product boundary is deliberate: Pedigree should not overclaim runtime execution until the runtime package, telemetry loop, identity model, and enforcement integrations are actually shipped.
