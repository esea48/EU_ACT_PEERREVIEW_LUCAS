# Responses to Clarifying Questions

## Autonomous Competitive Intelligence Agent

**System Owner:** Lucas Barrios<br/>**Auditor:** Ellen Sea <br/>**Date:** May 28, 2026



---

## Q1: Can the system send emails without a human approving each run?

**Lucas's Answer:**

Currently, the system CAN send emails automatically without human approval on each run. The architecture is built on n8n workflows that can be scheduled to run autonomously. However, in my actual usage during the course project:

1. **Current Practice:** I manually trigger each campaign run and review the generated emails before they're sent. This is a personal workflow practice, not a system-enforced control.


1. **System Capability:** The n8n workflow could be set to run on a schedule (e.g., every Monday) and automatically send emails without any human checkpoint. The code doesn't have a built-in "must approve" gate.


1. **What "intended to be reviewed" means:** You're correct to flag this language. It's aspirational, not architectural. A human review step is planned but not enforced by the system design. I can skip it if I want to, or I could enable automated scheduling.


**Impact on your audit:** Your provisional assumption is correct. The system is capable of autonomous operation without mandatory human review. The oversight model is weaker than ideal because it depends on my discipline rather than system constraints.



---

## Q2: Do outbound emails disclose that they are AI-generated?

**Lucas's Answer:**

**No, the outbound emails do not currently disclose that they are AI-generated.**

The email templates include:

- Personalized greeting (company name, pain point)
- Value proposition for Kairos Consulting
- Call-to-action (book a call, reply for more info)
- Professional signature (Lucas Barrios, AI & Digitalization Consultant, Kairos Consulting Group)


What's missing:

- No footer stating "This message was generated with AI assistance"
- No disclosure in the body text
- No indication to recipients that AI drafted or personalized the content
- Recipients would reasonably assume a human wrote each email individually


**Why I didn't include it:** Honestly, I was focused on making the outreach look professional and personal. I worried that "AI-generated" disclosure might reduce response rates or make the outreach seem less genuine. I didn't consider the EU AI Act Article 52 implications during development.

**Impact on your audit:** Your provisional assumption is correct. This is a current compliance gap, not a theoretical future risk. If Article 52 applies to B2B outreach (which we should verify with legal counsel), I'm currently non-compliant.



---

## Q3: Does the system provide a mechanism for data subjects to request access, correction, or erasure of their data?

**Lucas's Answer:**

**No, there is no formal data subject rights mechanism currently in place.**

What exists:

- Internal opt-out list (a Google Sheet I maintain manually)
- If someone replies "unsubscribe" or "remove me," I add them to the opt-out list
- The system checks the opt-out list before sending future emails


What doesn't exist:

- No documented process for data subjects to submit GDPR rights requests
- No dedicated email address or web form for requests
- No 30-day response timeline commitment
- No process for handling access requests (Article 15 - "show me what data you have on me")
- No process for handling rectification requests (Article 16 - "correct my information")
- No process for handling erasure requests (Article 17 - "delete my data")


**Current gap:** A contact would need to:

1. Somehow discover they're in my system (they're not notified)
2. Find my email address (from outreach or my website)
3. Email me directly with their request
4. Hope I respond and handle it manually


This is not GDPR-compliant. The opt-out list is a bare minimum operational convenience, not a data subject rights mechanism.

**What I should do:**

1. Create privacy notice explaining data processing (even for B2B contacts)
2. Add contact information for GDPR requests to emails and website
3. Document a process for handling requests within 30 days
4. Train myself (or delegate to someone) on GDPR request handling


**Impact on your audit:** Your provisional assumption is correct. This is a significant GDPR gap regardless of EU AI Act classification.



---

## Q4: What legal basis has been documented for processing contact data collected via Hunter.io?

**Lucas's Answer:**

**No formal legal basis documentation exists. No Legitimate Interest Assessment (LIA) has been conducted or documented.**

**Current state:**

- I collect professional email addresses via Hunter.io (public domain search)
- I assume "Legitimate Interest" (Article 6(1)(f)) applies because:
    - B2B outreach to professional contacts
    - Publicly available email addresses
    - Professional context (not personal/sensitive data)
    - Reasonable expectation that consultants reach out to businesses


**What's missing:**

- No written Legitimate Interest Assessment documenting:
    - Purpose test (why I need this data)
    - Necessity test (whether I could achieve the goal another way)
    - Balancing test (my interests vs. data subjects' rights and freedoms)
    - Safeguards (what I'm doing to protect their interests)
- No documentation of alternative legal bases considered (consent, contract, legal obligation)
- No documented risk assessment


**Why this matters:** Without documented lawful basis, all downstream processing is legally questionable:

- CRM storage
- Outreach emails
- Engagement tracking
- Analytics


**What I should do:**

1. Conduct formal LIA for B2B professional contact processing
2. Document the three-part test (purpose, necessity, balancing)
3. Identify safeguards (opt-out mechanism, data minimization, retention limits)
4. Keep LIA on file as evidence of compliance due diligence
5. Consider whether consent would be more appropriate (though harder to obtain for cold outreach)


**Impact on your audit:** Your provisional assumption is correct. This is a foundational GDPR gap. Legitimate Interest is likely the right basis for B2B outreach, but without documentation, I can't prove compliance.



---

## Q5: Are data processing agreements in place with OpenAI and Anthropic, covering personal data passed through prompts?

**Lucas's Answer:**

**Data Processing Agreements are available from both providers but I have not formally reviewed or signed them.**

**Current state:**

**OpenAI:**

- Using GPT-4 via API for email personalization and content generation
- Personal data passes through API calls (contact names, company names, email addresses in prompts)
- OpenAI offers a DPA (Data Processing Addendum) for API customers
- I have NOT actively signed or reviewed the DPA
- Default API terms may not be GDPR-compliant for personal data processing


**Anthropic:**

- Using Claude Sonnet via API for research, analysis, and content refinement
- Personal data may pass through prompts (contact information, company details)
- Anthropic offers a DPA for API customers (I believe - need to verify)
- I have NOT actively signed or reviewed the DPA


**Why this is a problem:**

- Both providers are US-based (transfer to third country)
- Without DPAs, I'm not a "controller-processor" relationship under GDPR
- Without adequate safeguards, personal data transfer to US violates GDPR Chapter V
- I'm relying on default API terms, which may not meet GDPR standards


**What prompts contain personal data:** Example OpenAI prompt:

"Draft a personalized outreach email to [Contact Name] at [Company Name]. 

Their email is [email@domain.com]. Focus on their pain point: [specific challenge]."

This passes personal data through OpenAI's API.

**What I should do:**

1. Review and sign DPAs with both OpenAI and Anthropic
2. Verify DPAs include:
    - GDPR Article 28 processor obligations
    - Appropriate technical and organizational measures
    - Data deletion/return provisions
    - Sub-processor disclosure
    - Transfer mechanisms (Standard Contractual Clauses or adequacy decision)
3. Redesign prompts to minimize personal data if possible (use pseudonymization)
4. Document the controller-processor relationship


**Alternative approach:** Use EU-based AI providers or self-hosted models to avoid cross-border transfer issues entirely.

**Impact on your audit:** Your provisional assumption is correct. DPAs are available but not actively signed. This is a GDPR Chapter V compliance gap independent of the Article 6 lawful basis issue.



---

## Summary for Auditor

Thank you for these questions - they've exposed significant compliance gaps I wasn't fully aware of during development:

**Confirmed gaps:**

1. ✗ No mandatory human review enforcement (system capable of autonomous operation)
2. ✗ No AI disclosure in outbound emails (Article 52 gap if applicable)
3. ✗ No formal data subject rights mechanism (GDPR Articles 15-17 gap)
4. ✗ No documented legal basis / LIA (GDPR Article 6 gap)
5. ✗ No signed DPAs with US providers (GDPR Article 28 & Chapter V gap)


**Impact on classification:** Your audit will likely identify more significant compliance issues than my self-audit did. As the builder, I normalized these gaps as "development shortcuts" or "something to address before full production." An external auditor rightfully flags them as current compliance failures, not future enhancements.

**Next steps I should take:**

1. Immediate: Add AI disclosure to email templates (Article 52)
2. Week 1: Conduct and document Legitimate Interest Assessment
3. Week 2: Review and sign DPAs with OpenAI and Anthropic
4. Week 3: Create data subject rights request process
5. Month 1: Implement mandatory human review checkpoint in n8n workflow


**Key learning:** External audits catch what builders rationalize. I told myself "it's just a course project" and "I'll add compliance later." Your questions made me realize these aren't future enhancements - they're current obligations I'm not meeting.



---


**Lucas Barrios**<br/>AI Integration Consultant<br/>Kairos Consulting Group<br/>May 28, 2026



---

## Note to Auditor

Feel free to cite these responses in your audit report. I acknowledge these gaps and appreciate the external perspective. Your questions were specific, evidence-based, and focused on the right compliance areas. This is exactly what peer audit should accomplish.

If you need any clarification or additional information about the system architecture, let me know.


