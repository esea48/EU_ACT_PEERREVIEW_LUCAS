### Annotated System Brief

**Legend:**
- 🔴 **Risk tier relevant** — affects EU AI Act classification
- ❓ **Unclear / needs clarification** — can't form a view without more info
- 📋 **Obligation trigger** — suggests a specific compliance obligation applies


---
#### Section 1: System Overview

> "identifies potential B2B clients, researches their business context, finds professional decision-maker contacts, and prepares sales material"
🔴 This is an automated system that **profiles individuals** for commercial targeting — relevant to risk tier and GDPR.
> "reduces manual research time by gathering public company information, assessing where AI automation may be useful"
❓ "Public company information" is vague — does this include scraping LinkedIn, review sites, or other sources with their own ToS restrictions?
> "creating structured reports and CRM records for review"
📋 CRM records containing personal data = **data controller obligations** under GDPR.

---
#### Section 2: Technical Architecture

> "These may be entered manually, triggered by Kairos_new, or scheduled through n8n"
❓ "Scheduled" runs mean the system can initiate research on individuals **without a human triggering it** — this affects the autonomy level assessment.
> "Hunter.io to find professional work contact details linked to a company domain"
🔴 Collecting personal contact data automatically = **personal data processing** under GDPR, regardless of it being "professional." 📋 Legitimate interest basis needs to be documented. Right to erasure applies.
> "Personal data is limited to business contact information such as name, work email, job title, employer, and email engagement data if outreach is sent"
❓ "Email engagement data" (opens, clicks) — this is **behavioural tracking data**, which is a step beyond passive collection. Is this disclosed to recipients?
> "uses OpenAI for structured company analysis and Anthropic Claude for opportunity scoring, engagement strategy generation, and reply analysis"
🔴 Two third-party AI providers processing data — **data processing agreements** needed with both. 📋 If personal data flows to OpenAI/Anthropic servers, this may involve **international data transfers** requiring safeguards under GDPR Chapter V.
> "It does not train its own model or learn from past cases. Its behaviour is fixed by code, prompts, database state, and current research inputs."
🔴 Relevant to risk tier — no continuous learning reduces some risk, but doesn't eliminate it.

---
#### Section 3: Human Oversight Model

> "Human oversight is provided by Lucas Barrios through the Kairos admin interface, local reports, Slack notifications, and review scripts"
🔴 **Single point of oversight** — one named individual. This is a fragile oversight model. ❓ What happens if Lucas is unavailable? Is there a backup or deputy?
> "Reports and CRM tasks are intended to be reviewed before sales decisions are acted on"
❓ "Intended to be" is not the same as "are required to be." Is this enforced by the system, or just a stated intention?
> "Humans can override the system by editing or deleting CRM records, archiving or pausing email sequences"
📋 Override capability exists — but is it **logged**? Auditability of human interventions matters for compliance.
> "Domains can also be added to an opt-out list"
📋 Opt-out mechanism exists — but is there a process for **contacts to request removal** themselves? GDPR requires this to be accessible to data subjects, not just managed internally.

---
#### Section 4: Deployment Context and Affected Parties

> "The system would be deployed by Kairos Consulting as an internal sales and research tool"
❓ "Would be deployed" — is this live, in testing, or hypothetical? Compliance obligations differ.
> "Affected parties include... business contacts whose professional details are collected or emailed"
🔴 Third parties are affected who **never consented** and may not know they're in the system. This is the core GDPR tension. 📋 **Privacy notices** and a **legitimate interest assessment (LIA)** are likely required.
> "Competitors may be mentioned in reports, but the system does not make pricing, bidding, trading, employment, credit, or legal decisions"
🔴 Explicitly scoping out high-risk decision categories — relevant to EU AI Act risk tier classification (supports an argument for limited/minimal risk).

---
#### Section 5: Development and Ownership

> "The system was built by Lucas Barrios, AI Integration Consultant and operator of Kairos Consulting"
❓ Is Lucas acting as both **developer and deployer**? Under the EU AI Act, provider and deployer obligations may both apply to the same person here — this needs clarifying.
📋 If Kairos Consulting is a sole operator, **documentation and record-keeping obligations** fall entirely on Lucas with no organisational backstop.
