# AI Regulatory and Assurance Map

Date: 2026-06-06  
Status: Living compliance planning document  
Audience: Leadership, product, engineering, security, sales, legal/compliance advisors  
Owner needed: Security/compliance lead plus outside counsel

## Purpose

Pedigree is being designed for enterprise customers. That means we should expect security reviews, AI governance reviews, privacy reviews, vendor risk questionnaires, SOC report requests, and sector-specific compliance questions before large customers trust the product.

This document maps the major AI, security, privacy, and assurance frameworks Pedigree should track as it grows.

This is not legal advice. It is an operating map for planning product controls, policies, audit evidence, and customer conversations. Outside counsel and a qualified auditor should validate all legal and assurance interpretations before customer commitments are made.

## Executive Summary

Pedigree should assume it will need to live under four overlapping compliance layers:

1. AI governance and algorithmic accountability.
2. Security and trust assurance, especially SOC 2 Type 2.
3. Privacy and data protection.
4. Sector-specific enterprise requirements, especially healthcare, financial services, employment, education, and public-sector customers.

The product direction makes this more important, not less. Pedigree will map human responsibilities, ingest company context, process meeting transcripts, generate agent manifests, recommend tool permissions, and eventually help deploy or govern agents that touch customer data. Enterprise buyers will ask whether we can prove:

- What AI systems exist.
- Who owns them.
- What data they use.
- What decisions they influence.
- What approvals are required.
- What audit trail exists.
- What controls prevent misuse.
- What third parties and subprocessors are involved.
- What happens during incidents, drift, bias, or policy violations.

Pedigree's product thesis is aligned with this compliance direction: governed agents need inventory, ownership, risk classification, approvals, source evidence, logs, and lifecycle review.

## Priority Compliance Posture

### Near-Term

Build toward SOC 2 Type 2 readiness, NIST AI RMF alignment, privacy-by-design, AI inventory, and customer-facing security documentation.

### Mid-Term

Add formal AI governance controls, DPIA/AI impact assessment workflows, model/provider register, incident response, vendor risk management, and evidence capture.

### Enterprise

Support SOC 2 Type 2, ISO/IEC 42001 readiness, sector-specific overlays, and exportable compliance evidence for customer vendor reviews.

SOC 1 Type 2 should remain a future consideration unless Pedigree becomes part of customers' internal control over financial reporting.

## Applicability Matrix

| Framework or Law | Why Pedigree Should Track It | Likely Applicability | Product Implications | Source |
| --- | --- | --- | --- | --- |
| SOC 2 Type 2 | Enterprise SaaS buyers commonly request it for vendor risk | High | Security controls, evidence, monitoring, access control, change management, incident response | [AICPA SOC 2 guide](https://www.aicpa-cima.com/cpe-learning/publication/soc-2-reporting-on-an-examination-of-controls-at-a-service-organization-relevant-to-security-availability-processing-integrity-confidentiality-or-privacy-OPL) |
| SOC 1 Type 2 | Relevant if customer financial reporting controls rely on Pedigree | Low now, possible later | ICFR-specific controls if Pedigree affects financial reporting processes | [AICPA SOC overview](https://www.aicpa-cima.com/soc4so?8f395f16_page=6&f2f743e8_page=5) |
| SOC 3 | Public summary version of SOC 2-style assurance | Medium later | Marketing-friendly assurance report after SOC 2 maturity | [AICPA SOC 3 topic](https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-3) |
| NIST AI RMF | Voluntary AI risk framework many US enterprises understand | High | AI risk management lifecycle, govern/map/measure/manage practices | [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) |
| ISO/IEC 42001 | AI management system standard | Medium to high later | Formal AI governance program, policies, objectives, continual improvement | [ISO/IEC 42001](https://www.iso.org/standard/81230.html) |
| EU AI Act | Broad AI regulation with risk-based obligations | Medium now, high if EU customers or high-risk use cases | AI inventory, role classification, risk classification, transparency, high-risk controls | [EU AI Act overview](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai) |
| GDPR | Personal data processing and automated decision-making rights | High if EU data/customers | Data minimization, lawful basis, DPIA, rights, transfer controls, Article 22 awareness | [GDPR text](https://eur-lex.europa.eu/eli/reg/2016/679/oj) |
| Colorado AI Act / ADAI | US state AI discrimination law for high-risk decisions | Medium if customers use Pedigree for consequential decisions in Colorado | Impact assessments, risk management, disclosures, human appeal, algorithmic discrimination controls | [Colorado AG ADAI](https://coag.gov/ai/) |
| California CCPA/CPRA | Privacy law and automated decision-making rulemaking | High for California consumers/employees | Privacy notices, data rights, sensitive data controls, ADMT watchlist | [CPPA regulations](https://cppa.ca.gov/regulations/consumer_privacy_act.html) |
| FTC Safeguards Rule / GLBA | Financial-sector customer data safeguards | Medium for finance customers | Written security program, service provider controls, breach reporting | [FTC Safeguards Rule](https://www.ftc.gov/business-guidance/resources/ftc-safeguards-rule-what-your-business-needs-know) |
| HIPAA Security Rule | Healthcare protected health information | Medium if healthcare customers upload PHI | Administrative, physical, technical safeguards; BAA readiness if business associate | [HHS HIPAA Security Rule](https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html) |
| NYDFS 23 NYCRR 500 | Cybersecurity requirements for NY financial services | Medium if serving covered financial institutions | Customer vendor reviews, MFA, incident reporting, risk assessment alignment | [NYDFS cyber regulation](https://www.dfs.ny.gov/cyber) |
| SEC Cybersecurity Disclosure Rules | Public company incident/risk governance disclosure | Indirect but important for public-company customers | Incident response, customer notification, materiality support, audit evidence | [SEC cybersecurity disclosure](https://www.sec.gov/corpfin/secg-cybersecurity) |
| NYC AEDT Law | Automated employment decision tools in NYC | Low unless HR/hiring use cases | Avoid HR decision automation or add bias audit/notice controls | [NYC AEDT](https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page) |
| Utah AI Policy Act | Generative AI consumer disclosures | Low to medium | AI interaction disclosures in regulated occupations or consumer interactions | [Utah Code 13-77-103](https://le.utah.gov/xcode/Title13/Chapter77/13-77-S103.html?v=C13-77-S103_2025050720250507) |

## SOC Frameworks

### SOC 2 Type 2

SOC 2 is the highest-priority assurance target for Pedigree because enterprise SaaS customers commonly request it during vendor security review.

A SOC 2 examination evaluates controls relevant to the Trust Services Criteria: security, availability, processing integrity, confidentiality, and privacy. The AICPA describes SOC 2 as an examination of controls at a service organization relevant to those criteria, and notes that customers and business partners request SOC 2 reports to assess risks associated with outsourcing services. [AICPA SOC 2 guide](https://www.aicpa-cima.com/cpe-learning/publication/soc-2-reporting-on-an-examination-of-controls-at-a-service-organization-relevant-to-security-availability-processing-integrity-confidentiality-or-privacy-OPL)

Type 1 vs Type 2:

- Type 1: design of controls at a point in time.
- Type 2: design and operating effectiveness over a review period, often 3 to 12 months.

Pedigree should plan for Type 2 because serious enterprise customers care about whether controls operate consistently over time.

Likely SOC 2 scope for Pedigree:

- Security as the baseline category.
- Confidentiality if customer documents, transcripts, company context, or manifests contain sensitive business data.
- Availability when customers rely on Pedigree for ongoing operational governance.
- Processing integrity if outputs materially affect customer workflows or agent permissions.
- Privacy if Pedigree stores or processes personal data beyond limited business contact data.

Core control areas to build:

- Asset inventory.
- Data classification.
- Access control and least privilege.
- MFA and SSO roadmap.
- Secure SDLC.
- Change management.
- Vulnerability management.
- Vendor and subprocessor management.
- Incident response.
- Backup and recovery.
- Logging and monitoring.
- Risk assessment.
- Security awareness training.
- Customer data handling.
- Encryption in transit and at rest.
- Secrets management.
- AI provider and model-use governance.

Pedigree-specific evidence to preserve:

- Which user generated or approved an agent.
- Which source context was used.
- Which model/provider processed data.
- Which prompt/manifest version was generated.
- Which blocked actions and approval gates were included.
- Which exports were downloaded.
- Which context documents were uploaded, retained, or deleted.
- Which runtime package status was assigned.

### SOC 1 Type 2

SOC 1 reports are focused on controls at a service organization that are relevant to user entities' internal control over financial reporting. AICPA materials distinguish SOC 1 from SOC 2 and SOC 3 and place SOC 1 under service organization controls relevant to internal control over financial reporting. [AICPA SOC overview](https://www.aicpa-cima.com/soc4so?8f395f16_page=6&f2f743e8_page=5)

Pedigree likely does not need SOC 1 at the start.

SOC 1 becomes relevant if Pedigree:

- Processes financial transactions.
- Generates outputs that customers rely on for financial statement preparation.
- Controls approvals or workflows related to revenue recognition, billing, payroll, expenses, financial close, or audit evidence.
- Becomes embedded in a customer's internal control over financial reporting.

Near-term stance:

> Pedigree should design strong controls now, but defer SOC 1 until customers or product scope make it necessary.

### SOC 3

SOC 3 is a general-use report relevant to the same broad trust services categories as SOC 2, but it is intended for wider public distribution. AICPA identifies SOC 3 as the Trust Services Criteria report for general use. [AICPA SOC 3 topic](https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-3)

Pedigree should consider SOC 3 only after completing SOC 2 Type 2.

Use case:

- Website trust page.
- Sales collateral.
- Partner assurance.
- Lighter public proof for prospects before NDA.

### SOC for Cybersecurity

SOC for Cybersecurity is broader than SaaS service organization reporting. It can be used to report on an entity's cybersecurity risk management program and controls. Pedigree should track it as a future possibility, but SOC 2 Type 2 is the more immediate enterprise SaaS target.

### SOC for Supply Chain

SOC for Supply Chain is for production, manufacturing, or distribution systems. It is unlikely to be relevant unless Pedigree becomes deeply involved in supply-chain agent orchestration or physical goods workflows.

## AI Governance Frameworks

### NIST AI RMF

The NIST AI Risk Management Framework is voluntary, but it is one of the most important US-aligned AI governance frameworks. NIST says the AI RMF is intended to improve the ability to incorporate trustworthiness considerations into the design, development, use, and evaluation of AI products, services, and systems. [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework)

NIST AI RMF functions:

- Govern.
- Map.
- Measure.
- Manage.

Pedigree should align product artifacts to these functions:

- Govern: AI policy, owners, roles, review process, risk appetite.
- Map: system inventory, use case context, affected stakeholders, data sources.
- Measure: evaluations, bias checks, performance, robustness, security tests.
- Manage: risk treatment, approvals, monitoring, incident response, retirement.

Pedigree product alignment:

- The org map and responsibility map support governance and ownership.
- The manifest supports system inventory and risk classification.
- Workflow patterns support predictable task boundaries.
- Approval gates and blocked actions support risk treatment.
- Org Sync and daily self-check support monitoring and lifecycle review.

### ISO/IEC 42001

ISO/IEC 42001 specifies requirements for establishing, implementing, maintaining, and continually improving an artificial intelligence management system. ISO describes it as the world's first AI management system standard. [ISO/IEC 42001](https://www.iso.org/standard/81230.html)

Pedigree should not rush into ISO 42001 certification before product-market fit, but it should borrow the structure:

- AI policy.
- AI objectives.
- Roles and responsibilities.
- Risk assessment.
- Impact assessment.
- AI system inventory.
- Supplier management.
- Monitoring and continuous improvement.
- Documentation and evidence.

Why it matters:

- Enterprise buyers may start asking whether AI vendors have a formal AI management system.
- ISO 42001 can complement SOC 2 by covering AI-specific governance that SOC 2 does not fully address.
- It can help Pedigree organize compliance across many future AI laws.

## AI Regulations

### EU AI Act

The EU AI Act is a risk-based AI regulation. The European Commission describes it as introducing a uniform framework across EU countries, with categories including minimal risk, transparency obligations, high-risk systems, and prohibited/unacceptable-risk practices. [European Commission AI Act](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)

Why Pedigree should care:

- EU customers may ask for AI Act readiness.
- US customers with EU operations may ask for it.
- Pedigree-generated agents may be used in high-risk domains.
- Pedigree's product itself helps with AI inventory, risk classification, human oversight, technical documentation, logs, and governance evidence.

Important concepts:

- Provider vs deployer role.
- Prohibited AI practices.
- High-risk AI systems.
- General-purpose AI model obligations.
- Transparency obligations.
- Technical documentation.
- Logging.
- Human oversight.
- Accuracy, robustness, and cybersecurity.
- Fundamental rights impact assessment for certain deployers.

Pedigree should build:

- AI system inventory.
- Use-case risk classification.
- Provider/deployer role tagging.
- Prohibited-use flags.
- High-risk domain flags.
- Human oversight fields.
- Technical documentation export.
- Data source/provenance tracking.
- Evaluation and monitoring records.
- Incident/escalation records.

High-risk areas to treat carefully:

- Employment.
- Education.
- Credit/lending.
- Insurance.
- Healthcare and medical workflows.
- Housing.
- Legal services.
- Essential public services.
- Biometric identification or categorization.
- Law enforcement or public-sector decision support.

### Colorado AI Act / Anti-Discrimination in AI Law

Colorado's AI law focuses on high-risk AI systems and algorithmic discrimination in consequential decisions. The Colorado Attorney General states that the law covers high-risk AI used in decisions with significant effects in education, employment, financial/lending services, essential government services, housing, insurance, and legal services. It also requires disclosure when consumers interact with AI systems intended to interact with them. [Colorado Attorney General ADAI](https://coag.gov/ai/)

Colorado legislation later extended the effective date of SB24-205 requirements to June 30, 2026. [Colorado SB25B-004](https://leg.colorado.gov/bills/SB25B-004)

Why Pedigree should care:

- It is one of the strongest US state AI laws.
- It maps closely to the kind of risk controls Pedigree already wants: risk management, impact assessments, annual review, consumer notice, correction, appeal, and algorithmic discrimination monitoring.
- Customers may ask whether Pedigree helps them document high-risk AI governance.

Pedigree should build:

- Consequential-decision flags.
- Algorithmic discrimination risk review.
- Impact assessment templates.
- Annual review reminders.
- Human appeal / review documentation where relevant.
- Consumer disclosure support when agents interact with people.

### California CCPA/CPRA and Automated Decision-Making Watchlist

California privacy law is important because Pedigree may process employee, customer, or prospect data for California residents. The California Privacy Protection Agency maintains CCPA/CPRA regulations and has continued rulemaking around consumer privacy rights. [CPPA regulations](https://cppa.ca.gov/regulations/consumer_privacy_act.html)

Pedigree should prepare for:

- Privacy notices.
- Data access, deletion, and correction workflows.
- Sensitive personal information limits.
- Vendor/subprocessor disclosures.
- Retention policies.
- Automated decision-making technology rulemaking watchlist.

Product implication:

Pedigree should separate "AI-assisted drafting and recommendation" from "automated consequential decision-making." The latter creates more regulatory exposure.

### NYC Automated Employment Decision Tool Law

NYC's AEDT law prohibits employers and employment agencies from using automated employment decision tools unless the tool has had a bias audit within one year, audit information is publicly available, and required notices are provided to candidates or employees. [NYC AEDT](https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page)

Pedigree should avoid early HR/hiring decision automation. If Pedigree supports HR or hiring workflows later, it will need:

- Use-case gating.
- Bias audit evidence.
- Candidate/employee notice support.
- Alternative assessment process support.
- Vendor responsibility mapping.

### Utah AI Policy Act

Utah law requires disclosure in certain generative AI interactions. Utah Code states that a supplier using generative AI in connection with a consumer transaction must disclose that the individual is interacting with generative AI and not a human if the individual asks or otherwise prompts about whether AI is being used. [Utah Code 13-77-103](https://le.utah.gov/xcode/Title13/Chapter77/13-77-S103.html?v=C13-77-S103_2025050720250507)

Pedigree should support clear AI disclosure copy for generated customer-facing agents.

### US Federal AI Landscape

As of this document date, the US does not have one comprehensive federal AI law equivalent to the EU AI Act. The federal landscape is made of executive actions, agency enforcement, civil rights law, consumer protection law, sector-specific rules, federal procurement expectations, and voluntary frameworks such as NIST AI RMF.

Pedigree should assume US federal risk will come through:

- FTC unfair/deceptive practices enforcement.
- EEOC and civil rights enforcement for employment discrimination.
- CFPB and fair lending laws for financial decisions.
- HHS rules for healthcare.
- SEC disclosure obligations for public-company customers.
- Federal procurement and security requirements for government customers.

## Privacy and Data Protection

### GDPR

GDPR applies when processing personal data in the EU/EEA context. It is especially important for AI systems because AI often depends on personal data, profiling, automated decision-making, and cross-border transfers. [GDPR text](https://eur-lex.europa.eu/eli/reg/2016/679/oj)

Pedigree should prepare for:

- Lawful basis documentation.
- Data minimization.
- Purpose limitation.
- Data subject rights.
- Processor/subprocessor agreements.
- International transfer controls.
- DPIAs for high-risk processing.
- Article 22 awareness for solely automated decisions with legal or similarly significant effects.

Product implications:

- Do not treat meeting transcripts and org data as harmless.
- Give admins retention controls.
- Track which model/provider received which data.
- Support deletion/export of customer data.
- Avoid automated decisions about people unless explicitly approved and controlled.

### CCPA/CPRA

Pedigree should treat California privacy requirements as a baseline for US privacy readiness:

- Notice at collection.
- Data rights.
- Sensitive data handling.
- Vendor contracts.
- Retention disclosure.
- Opt-out mechanics where relevant.

### HIPAA

HHS states that the HIPAA Security Rule requires covered entities to implement appropriate administrative, physical, and technical safeguards to ensure the confidentiality, integrity, and availability of electronic protected health information. [HHS HIPAA Security Rule](https://www.hhs.gov/hipaa/for-professionals/security/index.html?obref=obinsite)

Pedigree should not accept PHI casually.

If healthcare customers upload PHI or use Pedigree in workflows involving PHI, Pedigree may need:

- Business associate agreement readiness.
- HIPAA-aligned access controls.
- Audit controls.
- Encryption.
- Risk analysis.
- Workforce training.
- Incident/breach processes.
- Minimum necessary handling.

Near-term stance:

> Healthcare demos should use de-identified or synthetic data unless a formal healthcare compliance plan is in place.

## Financial Services and Public Company Rules

### FTC Safeguards Rule / GLBA

The FTC Safeguards Rule requires covered financial institutions to develop, implement, and maintain an information security program with administrative, technical, and physical safeguards designed to protect customer information. [FTC Safeguards Rule](https://www.ftc.gov/business-guidance/resources/ftc-safeguards-rule-what-your-business-needs-know)

Pedigree should expect financial-services customers to ask for:

- Written information security program.
- Risk assessment.
- Access controls.
- Encryption.
- Secure development.
- Monitoring.
- Incident response.
- Vendor management.
- Breach notification support.

### NYDFS 23 NYCRR 500

NYDFS cybersecurity regulation applies to many financial services companies regulated by the New York Department of Financial Services. NYDFS describes Part 500 as establishing cybersecurity requirements for financial services companies, with amendments announced in 2023. [NYDFS cyber regulation](https://www.dfs.ny.gov/cyber)

Pedigree may not be directly covered, but covered customers will pass requirements down through vendor risk management.

### SEC Cybersecurity Disclosure Rules

The SEC adopted rules to standardize public-company disclosures around cybersecurity risk management, strategy, governance, and incidents. [SEC cybersecurity disclosure](https://www.sec.gov/corpfin/secg-cybersecurity)

Pedigree should help public-company customers by maintaining:

- Clear incident response process.
- Customer notification process.
- Security contact.
- Logs and evidence.
- Vendor/subprocessor list.
- Material-impact support information.

## Product Design Rules for Pedigree

### Avoid Early High-Risk Automation

Early product positioning should avoid claiming Pedigree makes or automates consequential decisions in employment, lending, housing, insurance, healthcare, legal services, education, or government benefits.

Safer language:

- "Draft."
- "Recommend."
- "Summarize."
- "Prepare for review."
- "Flag for human approval."
- "Generate a governed package."

Riskier language:

- "Decide."
- "Approve."
- "Reject."
- "Automatically act."
- "Replace review."
- "Make the final decision."

### Build AI Inventory as a Core Feature

Each agent record should include:

- Owner.
- Purpose.
- Use case.
- Risk tier.
- Human oversight model.
- Data sources.
- Model/provider.
- Tools.
- Approval gates.
- Blocked actions.
- Evaluation status.
- Deployment status.
- Last review date.
- Retirement date.

### Build Impact Assessment Workflows

Each high-risk or sensitive agent should have:

- Use-case description.
- Affected stakeholders.
- Data categories.
- Consequential decision flag.
- Bias/discrimination risk.
- Security risk.
- Privacy risk.
- Human oversight plan.
- Monitoring plan.
- Incident response plan.
- Reviewer signoff.

### Build Evidence by Default

Enterprise compliance is evidence. Product events should create evidence:

- User approved manifest.
- Reviewer rejected workflow.
- Blocked action included.
- Export generated.
- Source context used.
- Model called.
- Runtime target selected.
- Policy artifact generated.
- Agent retired.

### Separate Prompt, Policy, and Runtime Enforcement

Pedigree must keep three layers distinct:

1. Prompt instructions: behavioral guidance.
2. Manifest policy: governance contract.
3. Runtime enforcement: actual technical restriction.

This distinction will matter in SOC 2 reviews, AI governance reviews, and customer security reviews.

## Minimum Control Roadmap

### 0-3 Months

- Appoint security/compliance owner.
- Create data classification policy.
- Create acceptable use / prohibited AI use policy.
- Create AI system inventory fields.
- Create model/provider register.
- Create subprocessor list.
- Add customer data retention policy.
- Add security incident response draft.
- Add access review process.
- Begin SOC 2 readiness checklist.

### 3-6 Months

- Implement role-based access control roadmap.
- Add audit log schema.
- Add AI impact assessment template.
- Add DPIA-style privacy assessment template.
- Add vendor risk management process.
- Add prompt/manifest change control.
- Add customer-facing security FAQ.
- Select SOC 2 readiness advisor or auditor.

### 6-12 Months

- Complete SOC 2 Type 1 or readiness assessment.
- Begin SOC 2 Type 2 observation period.
- Add SSO/MFA controls.
- Add vulnerability management.
- Add backup/recovery testing.
- Add incident tabletop.
- Add AI evaluation and red-team evidence.
- Add policy export for secure runtime roadmap.

### 12+ Months

- Complete SOC 2 Type 2.
- Consider SOC 3.
- Consider ISO/IEC 42001 readiness.
- Consider HIPAA BAA readiness if healthcare traction exists.
- Consider SOC 1 only if financial-reporting workflows require it.
- Add sector-specific compliance packs.

## Customer-Facing Compliance Message

Suggested language:

> Pedigree is being built as a governance-first AI-agent platform. Our product is designed to track ownership, source evidence, risk classification, human approval, blocked actions, model/provider use, and lifecycle state for generated agents. We are building toward SOC 2 Type 2 readiness and aligning our AI governance practices with NIST AI RMF and emerging AI regulations such as the EU AI Act and Colorado AI Act. Pedigree does not currently claim production autonomous execution, SOC certification, HIPAA compliance, or direct OpenShell/Microsoft Scout enforcement integration unless expressly stated in a customer agreement.

## Refresh Cadence

This document should be reviewed:

- Quarterly.
- Before enterprise sales cycles.
- Before healthcare, financial services, employment, education, or public-sector pilots.
- When new AI regulations pass.
- Before claiming any certification or compliance status.
- Before launching production runtime execution.

## Source Index

- AICPA SOC 2 guide: https://www.aicpa-cima.com/cpe-learning/publication/soc-2-reporting-on-an-examination-of-controls-at-a-service-organization-relevant-to-security-availability-processing-integrity-confidentiality-or-privacy-OPL
- AICPA Trust Services Criteria: https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022
- AICPA SOC overview: https://www.aicpa-cima.com/soc4so?8f395f16_page=6&f2f743e8_page=5
- NIST AI RMF: https://www.nist.gov/itl/ai-risk-management-framework
- ISO/IEC 42001: https://www.iso.org/standard/81230.html
- EU AI Act: https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai
- EU AI Act implementation timeline: https://ai-act-service-desk.ec.europa.eu/en/ai-act/eu-ai-act-implementation-timeline
- GDPR: https://eur-lex.europa.eu/eli/reg/2016/679/oj
- Colorado ADAI rulemaking: https://coag.gov/ai/
- Colorado SB25B-004: https://leg.colorado.gov/bills/SB25B-004
- California CPPA CCPA/CPRA regulations: https://cppa.ca.gov/regulations/consumer_privacy_act.html
- FTC Safeguards Rule: https://www.ftc.gov/business-guidance/resources/ftc-safeguards-rule-what-your-business-needs-know
- HHS HIPAA Security Rule: https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html
- NYDFS cybersecurity regulation: https://www.dfs.ny.gov/cyber
- SEC cybersecurity disclosure rules: https://www.sec.gov/corpfin/secg-cybersecurity
- NYC AEDT law: https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page
- Utah generative AI disclosure law: https://le.utah.gov/xcode/Title13/Chapter77/13-77-S103.html?v=C13-77-S103_2025050720250507

