# Peer Audit Report — Kairos Competitive Intelligence Agent
**Auditor:** Ellen Sea  
**System audited:** Autonomous Competitive Intelligence Agent — Kairos Consulting  
**Built by:** Lucas Barrios  
**Date:** May 2026  
**Version:** 2.0 — Updated following receipt of clarifying question responses (May 28, 2026)  
**Status:** Final

---

## Section 1: System Summary

The system is an autonomous B2B sales research and outreach tool built for Kairos Consulting. It takes a company name as input, researches that company using public web sources, identifies professional decision-maker contacts via Hunter.io, and scores AI automation opportunities using OpenAI and Anthropic Claude. Outputs include company intelligence reports, CRM records, and outbound emails sent to contacts who have not opted in to being contacted. Human oversight is provided by a single named individual — Lucas Barrios — who states he reviews outputs before sending, but this review is a personal workflow practice and is not enforced by the system. The system is confirmed live and capable of fully autonomous end-to-end operation including email dispatch.

---

## Section 2: Risk Classification

| | |
|---|---|
| **First-pass tier** | Limited Risk |
| **Justification** | The system does not operate in any Annex III high-risk area and makes no consequential decisions about individuals regarding employment, credit, or essential services. However, confirmed autonomous operation and the absence of any AI disclosure on outbound emails to unconsenting third parties triggers Article 50 transparency obligations, placing the system at Limited Risk rather than Minimal. |
| **Uncertainty** | The classification remains Limited Risk. However, the confirmed combination of autonomous operation, no AI disclosure, no lawful basis documentation, and active personal data transfer to US-based providers without DPAs represents a materially worse compliance posture than the system brief suggested. If the system scales beyond a single operator, a reassessment should be conducted. |

---

## Section 3: Role Map

| Party | Role | Key obligations |
|---|---|---|
| **Lucas Barrios / Kairos Consulting** | Provider and deployer | EU AI Act transparency obligations (Article 50); GDPR controller obligations including lawful basis, data subject rights, and record-keeping; DPA obligations with third-party AI vendors |
| **OpenAI** | Third-party AI processor | DPA available but not signed; processes personal data passed through prompts including contact names, email addresses, and company details |
| **Anthropic** | Third-party AI processor | Same as OpenAI; DPA status unconfirmed |
| **Hunter.io** | Data source / processor | Supplies professional contact data; Kairos is responsible for ensuring lawful basis for downstream use |
| **n8n** | Orchestration layer | Facilitates automated scheduling; confirmed capable of triggering outreach without human approval |

---

## Section 4: Compliance Findings

### Finding 1 — Article 50 EU AI Act: No AI disclosure on outbound emails
**Severity:** Blocking  
**Description:** Article 50 of the EU AI Act requires that individuals interacting with AI systems be informed they are doing so. Lucas has confirmed that outbound emails contain no disclosure — no footer, no body text, no indication of any kind that the message was AI-generated. Recipients are led to believe a human wrote each email individually. This is a confirmed active breach, not a theoretical risk. Lucas acknowledges he omitted disclosure deliberately to protect response rates, which does not constitute a valid exemption.  
**Recommended action:** Add a clear disclosure to all outbound email templates stating the message was prepared with AI assistance. Pause automated outreach until this is in place. Legal counsel should confirm precise wording required under Article 50 for this interaction type.  
**Escalation needed:** Yes — legal counsel.

---

### Finding 2 — GDPR Article 6: No documented lawful basis for contact data processing
**Severity:** Blocking  
**Description:** Lucas has confirmed that no Legitimate Interest Assessment has been conducted or documented. He states he assumes Legitimate Interest applies based on the B2B context and publicly available data, but assumption is not documentation. Without a completed three-part LIA — purpose test, necessity test, and balancing test — the lawful basis cannot be demonstrated to a regulator. All downstream processing built on this undocumented basis is legally exposed: CRM storage, outreach emails, engagement tracking, and analytics.  
**Recommended action:** Conduct and document a formal LIA before any further contact data is processed. If Legitimate Interest cannot be justified after completing the balancing test, an alternative lawful basis must be identified or the processing must cease.  
**Escalation needed:** Yes — legal counsel or DPO.

---

### Finding 3 — GDPR Articles 15–17: No data subject rights mechanism
**Severity:** Significant  
**Description:** Lucas has confirmed no formal mechanism exists. The only current process is an internal opt-out list maintained in a Google Sheet, checked before sending future emails. Data subjects have no way to discover they are in the system, no dedicated channel to submit GDPR rights requests, and no assurance of a response within the legally required 30-day window. Lucas acknowledges this is not GDPR-compliant.  
**Recommended action:** Implement a data subject rights intake process including a dedicated contact address, a documented response workflow, and a request log. A privacy notice should be added to outreach emails and the Kairos website explaining data processing and how to submit requests.  
**Escalation needed:** No — this can be resolved operationally without legal input, though legal review of the privacy notice wording is advisable.

---

### Finding 4 — GDPR Chapter V and Article 28: No DPAs with OpenAI or Anthropic
**Severity:** Blocking  
**Description:** Lucas has confirmed that personal data — including contact names, email addresses, and company details — is passed directly through API prompts to both OpenAI and Anthropic. Neither DPA has been reviewed or signed. Without active DPAs and a valid transfer mechanism such as Standard Contractual Clauses, this constitutes an unlawful international data transfer under GDPR Chapter V and a failure to establish the controller-processor relationship required by Article 28. Lucas has provided an example prompt demonstrating personal data is explicitly included in API calls.  
**Recommended action:** Review and sign DPAs with both OpenAI and Anthropic immediately. Verify each DPA covers Article 28 processor obligations, technical and organisational measures, sub-processor disclosure, and SCCs for US transfer. In parallel, redesign prompts to minimise or pseudonymise personal data where possible.  
**Escalation needed:** No — both providers have documented DPA processes. This is an administrative action within Lucas's control.

---

### Finding 5 — Human oversight: Autonomous operation confirmed, review not enforced
**Severity:** Significant  
**Description:** Lucas has confirmed the system is capable of fully autonomous end-to-end operation including email dispatch without any human checkpoint. His current practice of manual review is a personal discipline, not a system-level control. The n8n workflow can be scheduled to run and send emails without any approval gate. For a system contacting unconsenting third parties with AI-generated content, this represents a material oversight gap even at Limited Risk tier.  
**Recommended action:** Implement a mandatory approval gate in the n8n workflow before any outbound email is dispatched. This should be a system-level control, not a process intention.  
**Escalation needed:** No — this is an architectural change within Lucas's control.

---

## Section 5: Overall Recommendation

**Do not proceed with automated operation until Findings 1, 2, and 4 are resolved.**

Three blocking findings have been confirmed through direct responses from the system owner. The system is currently live with no AI disclosure on outbound emails, no documented lawful basis for processing personal data, and no DPAs with either US-based AI provider. These are not development gaps to be addressed before a future production launch — they are active compliance failures in an already-operating system. Lucas has acknowledged each gap and provided a remediation timeline.

Outreach should be paused immediately. The minimum required before resuming automated operation is: an AI disclosure added to all email templates (Finding 1), a signed DPA with OpenAI (Finding 4), and a documented LIA initiated (Finding 2). Finding 3 and Finding 5 should follow within the timelines Lucas has outlined. Once Findings 1, 2, and 4 are resolved and documented, the recommendation moves to **Proceed with conditions** pending completion of the remaining items.

---

## Section 6: What This Report Is Not

This report is an independent peer review conducted as part of a structured audit exercise. It is not a legal opinion, a formal conformity assessment under the EU AI Act, or a certification of any kind. The findings and recommendations reflect the reviewer's analysis of the system brief and the system owner's responses to clarifying questions as provided. All conclusions should be reviewed and verified with qualified legal counsel before any EU market placement or continued live operation involving personal data.
