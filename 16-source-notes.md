# Source Notes

Date: 2026-06-05

## Local Product Sources

This document set was prepared from the current MiniPedigree product docs and implementation context, including:

- Product requirements.
- Team alignment.
- Market vision.
- Agent onboarding playbook.
- Workflow catalog notes.
- Prompt engineering guide.
- Prompt inventory and evaluation notes.
- Architecture and governance docs.
- Current app behavior around people import, org mapping, company context, responsibility discovery, Org Sync, manifest generation, and export packages.

## Public Market Sources Reviewed

These sources were used to ground the market and competition sections. They should be refreshed before investor, customer, or public-facing use.

- Microsoft Scout / Microsoft 365 Blog: https://www.microsoft.com/en-us/microsoft-365/blog/2026/06/02/introducing-microsoft-scout-your-always-on-personal-agent/
- NVIDIA Hermes Agent plus NemoClaw/OpenShell technical blog: https://developer.nvidia.com/blog/deploy-self-evolving-agents-for-faster-more-secure-research-with-a-hermes-agent-and-nvidia-nemoclaw/
- Salesforce Agentforce: https://www.salesforce.com/artificial-intelligence/agentforce/
- ServiceNow AI Agents: https://www.servicenow.com/products/ai-agents.html
- UiPath Agentic Automation Platform: https://www.uipath.com/platform
- UiPath agentic automation launch: https://ir.uipath.com/news/detail/388/uipath-launches-the-first-enterprise-grade-platform-for-agentic-automation
- Glean: https://www.glean.com/
- Moveworks enterprise copilot: https://www.moveworks.com/us/en/platform/enterprise-copilot
- Google Gemini Enterprise Agent Platform: https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/gemini-enterprise-agent-platform/
- Anthropic Claude Enterprise: https://www.anthropic.com/product/enterprise
- OpenAI ChatGPT Workspace Agents: https://help-lb.openai.com/en/articles/20001143-chatgpt-workspace-agents-for-enterprise-and-business
- APQC Process Classification Framework: https://www.apqc.org/pcf

## Claims to Treat as Hypotheses

These should be validated through customer calls:

- Customers will pay $15k to $50k for a department workshop.
- The first ICP should be 200 to 5,000 employee organizations.
- The best first departments are customer success, support ops, RevOps, finance ops, professional services, and internal IT/business systems.
- Pedigree can become the system of record for agent intent.
- The strongest wedge is upstream agent onboarding and governance.
- Runtime-neutral manifest export will matter more than deep lock-in to one platform.
- Hermes agents deployed inside secure runtimes such as NVIDIA OpenShell will become an important open-runtime deployment path.
- Microsoft Scout-style agents will become an important Microsoft-native deployment path for Microsoft 365 and Entra-centered customers.

## Claims to Avoid Until Built

Do not say Pedigree currently provides:

- Production autonomous execution.
- Production fleet orchestration.
- Production HRIS/identity sync.
- Production runtime telemetry.
- Production OpenShell policy enforcement.
- Production Microsoft Scout integration.
- Production multi-tenant enterprise admin.
- Fully automated doc publishing without human review.
