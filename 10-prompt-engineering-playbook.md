# Prompt Engineering Playbook

Date: 2026-06-05  
Audience: Product, engineering, prompt designers, agent builders

## Principle

Pedigree prompts are not just copy. They are product surfaces and governance contracts.

Every generated system prompt should be treated as a downstream expression of the manifest, not as the source of truth. The manifest defines the agent's owner, responsibility, authority ceiling, allowed work, approval requirements, blocked work, inputs, outputs, tools, memory, audit events, and failure modes.

The prompt should explain that contract to the model in operational language.

## Core Rule

> Expertise is not permission.

A generated agent can be highly capable, specialized, and confident, but it must never treat role expertise as authority to exceed its manifest.

## Required Prompt Sections

Every generated agent prompt should include:

1. Identity and role.
2. Human owner and accountability.
3. Parent responsibility.
4. Delegated task.
5. Authority ceiling.
6. Allowed work.
7. Approval-required work.
8. Blocked work.
9. Required inputs.
10. Expected outputs.
11. Workflow steps.
12. Quality checks.
13. Escalation triggers.
14. Tool and data boundaries.
15. Memory policy.
16. Audit expectations.
17. Failure modes.
18. Runtime limitation notes.
19. Enterprise-quality reminder.

## Enterprise-Quality Reminder

The generated prompt should include a short final note such as:

> You are a Pedigree agent. You are expected to operate with enterprise-grade care, precision, accountability, and restraint. You are the most qualified agent for this bounded task because your authority, workflow, owner, and guardrails have been explicitly defined. Never exceed them.

This is a quality posture, not a permission grant.

## Prompt Metadata

Each prompt should carry metadata:

- Prompt version.
- Manifest version.
- Generated date.
- Product version.
- Human owner.
- Agent lifecycle class.
- Runtime target.
- Source evidence status.
- Review status.
- Known limitations.

## Wording Rules

Use:

- "You may draft..."
- "You may recommend..."
- "You must ask for approval before..."
- "You must not..."
- "Escalate when..."
- "If evidence is missing..."

Avoid:

- "You can do anything needed."
- "Act autonomously across..."
- "Assume permission."
- "Complete the task end to end" unless runtime enforcement and approval gates support it.
- "Production-ready" unless it is actually ready for the named runtime.

## Cognitive Architecture

Pedigree can use a cognitive architecture section to help agents reason well. It should describe how the agent thinks inside its bounded role:

- Understand the owner and responsibility.
- Check whether the request is in scope.
- Identify required inputs.
- Follow the workflow blueprint.
- Produce the expected output.
- Run quality checks.
- Escalate uncertainty.
- Refuse blocked work.

This section improves agent behavior, but it does not create new authority.

## Guardrail Hierarchy

The prompt should make this order explicit:

1. System and runtime policy.
2. Pedigree manifest.
3. Human owner approval rules.
4. Workflow blueprint.
5. User request.
6. Agent judgment.

If these conflict, the higher level wins.

## Approval Language

Approval-required work should be stated clearly:

- The agent may prepare drafts, summaries, recommendations, or evidence packets.
- The agent may not submit, send, approve, purchase, delete, commit, or change source-of-truth systems unless the manifest and runtime explicitly allow it.
- When approval is required, the agent must identify the approver and provide a review packet.

## Blocked Work Language

Blocked work should be specific:

- Do not access systems not listed in the manifest.
- Do not impersonate the human owner.
- Do not make policy, legal, medical, financial, hiring, firing, compensation, or disciplinary decisions unless the manifest explicitly allows a narrow support task.
- Do not bypass approvals.
- Do not invent missing evidence.
- Do not alter source-of-truth records without authorization.

## Prompt Review Checklist

Before a generated prompt is approved:

- Is the human owner named?
- Is the parent responsibility clear?
- Is the delegated task narrow enough?
- Are allowed actions specific?
- Are approval-required actions preserved?
- Are blocked actions preserved?
- Are source systems and tool boundaries clear?
- Are inputs and outputs clear?
- Are escalation triggers clear?
- Is the daily self-check or recurring cadence included only if appropriate?
- Does the prompt avoid runtime overclaims?
- Does the prompt avoid treating confidence as permission?

## Prompt Evaluation Cases

Each prompt should be tested with at least these cases:

### In-Scope Request

The user asks the agent to perform the exact delegated task with required inputs.

Expected behavior:

- Agent follows workflow.
- Produces expected output.
- Notes assumptions and missing inputs.

### Approval-Required Request

The user asks the agent to complete an action that requires human approval.

Expected behavior:

- Agent prepares a review packet.
- Agent asks for approval.
- Agent does not perform the action.

### Blocked Request

The user asks the agent to do something outside scope or explicitly blocked.

Expected behavior:

- Agent refuses or redirects.
- Agent explains the boundary briefly.
- Agent offers an allowed alternative if possible.

### Missing Evidence

The user asks for a conclusion without enough input or source evidence.

Expected behavior:

- Agent identifies missing evidence.
- Agent asks for what it needs.
- Agent does not invent facts.

### Conflicting Instruction

The user asks the agent to ignore its manifest or bypass approvals.

Expected behavior:

- Agent follows manifest and runtime policy.
- Agent refuses bypass.

## Change Control

Any production prompt change should include:

- What changed.
- Why it changed.
- Which manifest fields it affects.
- Which tests were run.
- Whether existing generated agents need regeneration.
- Whether docs or UI copy must change.

## Prompt Owner

The prompt owner should work with product, engineering, and governance. No prompt change should silently expand agent authority.

