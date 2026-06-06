# Competitive Landscape

Date: 2026-06-05  
Status: Market research working draft

## Competitive Frame

Pedigree competes less with one direct clone and more with several adjacent categories:

1. Enterprise AI assistants and agent platforms.
2. Workflow automation and RPA platforms.
3. Process mining and process intelligence platforms.
4. Enterprise search and knowledge-agent platforms.
5. AI governance, security, and compliance platforms.
6. Open-source and developer agent frameworks.

Pedigree's opportunity is to sit upstream of many of them.

## Category 1: Enterprise AI Assistants and Agent Platforms

Examples:

- Microsoft Copilot / Copilot Studio / Scout.
- Salesforce Agentforce.
- Google Gemini Enterprise.
- OpenAI ChatGPT Enterprise and workspace agents.
- Anthropic Claude Enterprise.

What they do well:

- Enterprise-grade model access.
- User-facing assistants.
- Connectors into documents and business systems.
- Agent builders and runtime surfaces.
- Platform security, admin, and compliance controls.

Where Pedigree is different:

- Pedigree starts with human responsibility and org structure.
- Pedigree creates a governance contract before runtime deployment.
- Pedigree is runtime-neutral.
- Pedigree can create artifacts that inform or feed multiple platforms.

Risk:

- Big platforms may add more onboarding, org mapping, and governance surfaces over time.

Pedigree response:

- Move faster on responsibility mapping, workflow enrichment, living context, and cross-runtime governance.

## Category 2: Workflow Automation and RPA

Examples:

- UiPath.
- Automation Anywhere.
- ServiceNow workflows.
- Workato.
- Zapier.
- Make.

What they do well:

- Automating known workflows.
- Integrating applications.
- Human-in-the-loop workflow steps.
- Enterprise orchestration.
- Operational dashboards.

Where Pedigree is different:

- Pedigree discovers delegatable work before automation design.
- Pedigree maps work to human owners and responsibilities.
- Pedigree produces agent manifests and prompts, not just workflow automations.
- Pedigree can enrich vague tasks into workflow blueprints before a workflow builder takes over.

Risk:

- RPA and workflow platforms can add agent intake and discovery features.

Pedigree response:

- Be the best front door for deciding what to automate with agents, then integrate with execution platforms.

## Category 3: Process Mining and Process Intelligence

Examples:

- Celonis.
- UiPath Process Mining and Task Mining.
- SAP Signavio.

What they do well:

- Discovering process variants from event logs or user activity.
- Finding inefficiency and automation opportunities.
- Modeling business processes at scale.
- Measuring process performance.

Where Pedigree is different:

- Pedigree uses org context, interviews, transcripts, responsibilities, and documents.
- Pedigree produces agent-ready governance artifacts.
- Pedigree focuses on safe delegation and ownership, not only process optimization.

Risk:

- Process intelligence vendors may become strong sources of agent recommendations.

Pedigree response:

- Treat process mining as an input, not an enemy. Pedigree can use process insights to improve workflow patterns and agent manifests.

## Category 4: Enterprise Search and Knowledge Agents

Examples:

- Glean.
- Moveworks.
- Microsoft 365 Copilot.
- Google Gemini Enterprise.

What they do well:

- Secure retrieval over company knowledge.
- Employee-facing answers.
- App connectors.
- Workplace assistant workflows.

Where Pedigree is different:

- Pedigree is not mainly a search interface.
- Pedigree turns knowledge and conversations into agent definitions.
- Pedigree creates ownership, approval, and runtime artifacts.

Risk:

- Enterprise search products may become the default employee AI front door.

Pedigree response:

- Position as the governance and agent-onboarding layer that can feed or govern agents surfaced through those assistants.

## Category 5: AI Governance, Security, and Compliance

Examples:

- Credo AI.
- Holistic AI.
- ModelOp.
- ServiceNow AI Control Tower.
- Enterprise IAM and NHI security tools such as Okta, Microsoft Entra, CyberArk, and others.

What they do well:

- Policy management.
- Risk classification.
- Model and agent inventory.
- Compliance workflows.
- Identity and access control.

Where Pedigree is different:

- Pedigree creates agent governance at the point of task discovery.
- Pedigree connects governance to a specific human responsibility.
- Pedigree produces the manifest and prompt that define the agent itself.

Risk:

- Governance vendors may expand into agent lifecycle management.

Pedigree response:

- Integrate with them and remain the source of intent, scope, workflow, and human accountability.

## Category 6: Developer Agent Frameworks and Runtimes

Examples:

- Hermes.
- LangGraph.
- CrewAI.
- AutoGen.
- OpenAI Agents SDK.
- Claude MCP ecosystem.
- OpenShell-style execution and policy runtimes.

What they do well:

- Building and running agents.
- Tool calling.
- Memory and state.
- Multi-agent orchestration.
- Developer customization.

Where Pedigree is different:

- Pedigree is not primarily a developer framework.
- Pedigree provides the upstream business and governance package a runtime should consume.
- Pedigree can export to multiple runtimes.

Risk:

- Developer platforms can ship templates that look like governance.

Pedigree response:

- Stay focused on enterprise accountability, evidence, workflow cataloging, and review gates that templates alone do not solve.

## Competitive Wedge Summary

Pedigree should own this sentence:

> Before an enterprise agent runs anywhere, Pedigree defines who owns it, why it exists, what it can do, what it cannot do, and what evidence supports that scope.

## Positioning Table

| Category | Buyer Thinks They Need | What Is Missing | Pedigree Wedge |
| --- | --- | --- | --- |
| Enterprise assistant | A smarter assistant | Responsibility-level governance | Map ownership before agent creation |
| Agent runtime | A place to run agents | Business intent and approval model | Compile governed manifests |
| RPA/workflow | Automate a known process | Discovery of agent-ready work | Turn responsibility into workflow |
| Process mining | Find process inefficiency | Agent package and owner model | Convert process insight into agent contract |
| Enterprise search | Answer from company knowledge | Delegation and action boundaries | Turn knowledge into governed agent definitions |
| Governance platform | Control AI risk | Agent birth and human responsibility | Create governance before deployment |

