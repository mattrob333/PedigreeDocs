# Market Vision

Date: 2026-06-05  
Status: Strategy working draft

## Executive Thesis

Enterprise AI is moving from chat assistants to autonomous and semi-autonomous agents that can read files, use tools, schedule work, call APIs, coordinate with other agents, and operate in the background.

That creates a new bottleneck. Enterprises do not only need better agents. They need a trustworthy way to decide:

- Which agents should exist.
- Whose authority those agents inherit.
- What work they may perform.
- What data they may access.
- When humans must approve.
- How cost, output, and policy behavior are audited.
- How the agent changes when the company changes.

Pedigree should own that onboarding layer.

The product category:

> The enterprise onboarding layer that turns human accountability into deployable, governed autonomous agents.

## Why Now

The market is converging from several directions:

- Enterprise assistants are becoming agent platforms.
- Workflow platforms are adding agentic automation.
- Process mining platforms are adding AI action layers.
- Security and governance tools are trying to control AI risk after deployment.
- Open runtimes and agent frameworks are making it easier to build agents, but harder to govern them consistently.
- Secure agent sandboxes are becoming a practical deployment layer, where filesystem, network, credential, and provider policy can be enforced outside the prompt.
- Always-on agents are moving from experimental demos toward enterprise products with identity, permissions, approvals, and background work.

This creates a gap for a neutral upstream system that maps business accountability into agent-ready artifacts.

Microsoft Scout is an important signal because it frames a new category of always-on agents that operate with their own identity, work across cloud/desktop/web, and stay inside organizational permissions, policies, and human approvals. NVIDIA's Hermes Agent plus NemoClaw/OpenShell example is an equally important signal on the open-runtime side: Hermes can run inside a sandbox where credentials are brokered, network access is policy-controlled, traces are observable, and learned skills/memory can persist across deployments.

Pedigree should be ready for both directions. Some customers will want Microsoft-native agents such as Scout. Others will want open, portable agents such as Hermes deployed inside secure runtimes like NVIDIA OpenShell. Pedigree's job is to produce the governed intent, workflow, policy, and package that can travel into either world.

## The Market Opening

The next enterprise agent wave will not look like one assistant in one browser tab. It will look like many role-specific agents operating across desktop, cloud, documents, messaging systems, source-of-truth apps, and background schedules.

The enterprise buyer will ask:

- Who requested this agent?
- Which human owner is accountable for it?
- What responsibility does it support?
- What business process does it touch?
- Which systems can it read?
- Which systems can it write to?
- What actions require approval?
- Which actions are blocked even with approval?
- What happens when the human changes roles?
- What happens when the org chart changes?
- What evidence proves the agent stayed inside scope?
- What was the cost, output quality, and business ROI?

Most runtimes answer execution questions: how to run, where to run, which model to call, which tools to invoke, how to schedule, and how to route outputs.

Pedigree answers onboarding questions: why this agent exists, who owns it, what it is allowed to do, what it must never do, and how it changes as the organization changes.

## Product Positioning

Category:

> AI agent onboarding and governance control plane.

One-liner:

> Pedigree turns human responsibilities into governed AI agents.

Longer positioning:

> Pedigree maps company context, org structure, responsibilities, and repeatable work into reviewable agent manifests. It helps teams decide what AI agents should exist, who owns them, which workflow they follow, which tools they may use, what requires approval, and what must stay blocked.

## Differentiation

### Against Chat Assistants

Chat assistants help people ask questions or complete tasks one conversation at a time. Pedigree creates governed agent artifacts tied to an owner, responsibility, workflow, and approval model.

### Against Runtime Platforms

Runtime platforms execute agents. Pedigree compiles the governance contract and onboarding package before the runtime executes anything.

### Against RPA and Workflow Automation

RPA and workflow automation usually start with a known process. Pedigree starts with human responsibilities and discovers which pieces of work should become governed agents.

### Against Process Mining

Process mining finds how work happens in systems. Pedigree turns responsibility discovery and team context into agent-ready manifests, prompts, and runtime packages.

### Against Governance-Only Tools

Governance-only tools often manage risk after models or agents exist. Pedigree creates governance as part of agent birth.

## Enterprise Value Proposition

### For Business Leaders

- Find where AI can safely create leverage.
- Avoid random agent sprawl.
- Tie every agent to a human owner and business responsibility.
- Turn AI adoption into a managed operating model.

### For IT and Platform Teams

- Receive structured manifests instead of vague requests.
- See tool, data, approval, and deployment needs up front.
- Support multiple runtimes without losing governance consistency.
- Reduce one-off agent builds.

### For Security and Compliance

- Review authority boundaries before deployment.
- Preserve approval-required and blocked work.
- Establish audit events and lifecycle rules.
- Keep prompt instructions separate from enforceable runtime policy.

### For Employees

- Make AI delegation less threatening and more specific.
- Show which work remains human-owned.
- Give teams a language for safe automation.
- Keep agents aligned as responsibilities change.

## The Big Bet

Companies will not want thousands of ungoverned agents. They will want an agent inventory that looks like an extension of the org chart: owned, bounded, reviewed, monitored, and updated.

Pedigree's bet is that the system of record for agent intent will be as important as the runtime that executes the agent.

## Runtime Vision

Pedigree should treat runtime choice as a deployment decision, not the core product identity.

The near-term runtime vision is:

1. Generate high-quality Hermes agent packages from Pedigree manifests.
2. Deploy those Hermes agents inside secure runtime environments such as NVIDIA OpenShell or OpenShell-like sandboxes, where network policy, credential brokering, provider access, and filesystem boundaries are enforced outside the prompt.
3. If a customer is Microsoft-first, support a Microsoft Scout-oriented path where Pedigree's manifest informs the agent's owner, delegated responsibility, approval boundaries, policy requirements, and operating context.
4. Keep the Pedigree manifest runtime-neutral so the same responsibility and governance model can be translated into Hermes, Scout-style agents, OpenAI/Claude agents, or future enterprise agent runtimes.

This matters because the market is headed toward long-running agents that operate across private data, public sources, local files, messaging channels, and business systems. Prompt-only governance will not be enough. Pedigree needs to be ready to hand its manifests to runtimes that enforce policy in code, identity, credentials, network rules, and audit trails.
