# Clarifying Questions Log — Kairos Competitive Intelligence Agent
**Auditor:** [Your name]  
**System audited:** Autonomous Competitive Intelligence Agent — Kairos Consulting  
**Built by:** Lucas Barrios  
**Date:** May 2026

---

## Purpose

This log documents the questions that must be resolved before the audit findings can be finalised. In each case, the question, its relevance to the audit, and the provisional assumption made in its absence are recorded.

---

## Summary Table

| # | Question | Why it matters | Provisional assumption |
|---|---|---|---|
| Q1 | Can the system send emails without human approval? | Determines whether the oversight model is enforced or aspirational — affects risk tier | Review is not enforced |
| Q2 | Do outbound emails disclose they are AI-generated? | Active vs. theoretical Article 50 breach | No disclosure is made |
| Q3 | Is there a mechanism for data subjects to access, correct, or delete their data? | Standalone GDPR Articles 15–17 obligation gap | No formal process exists |
| Q4 | What legal basis has been documented for Hunter.io contact data? | Without a documented LIA, all downstream processing is unlawful | No formal LIA exists |
| Q5 | Are DPAs in place with OpenAI and Anthropic? | Personal data in prompts may constitute a GDPR Chapter V transfer violation | DPAs not formally signed |

---

## Full Question Log

### Q1: Can the system send emails without a human approving each run?

**What I need to know:** Whether human review is enforced by the system before outreach is sent, or simply stated as an intended practice.

**Why it matters:** This is the most consequential architectural question in the audit. If emails can be sent autonomously on a schedule, the oversight model described in Section 3 of the brief is materially weaker than presented. This affects the risk tier assessment and the adequacy of human oversight mechanisms under the EU AI Act.

**Provisional assumption:** Review is not enforced. The phrasing "intended to be reviewed" in the brief signals a stated intention, not a system-level constraint.

---

### Q2: Do outbound emails disclose that they are AI-generated?

**What I need to know:** Whether recipients are informed, in any form, that the message was drafted or personalised by an AI system.

**Why it matters:** This determines whether the system has an active Article 50 compliance gap or a theoretical one. If no disclosure exists, this is a current breach, not a future risk. It also bears on whether the Limited Risk classification is stable or whether the deceptive interaction with unconsenting third parties warrants reconsideration.

**Provisional assumption:** No disclosure is currently made. The brief does not mention it.

---

### Q3: Does the system provide a mechanism for data subjects to request access, correction, or erasure of their data?

**What I need to know:** Whether a contact who discovers they are in the Kairos CRM can exercise their GDPR rights — specifically the right of access (Article 15), rectification (Article 16), and erasure (Article 17).

**Why it matters:** The brief mentions an internal opt-out list managed by Lucas, but that is an operational convenience, not a data subject rights mechanism. GDPR requires a documented process through which individuals can submit requests and receive a substantive response within 30 days. The absence of this process is a standalone compliance obligation gap, separate from the lawful basis question in Q4.

**Provisional assumption:** No formal data subject rights process exists. The opt-out list is the closest mechanism described, but it is internally managed and not accessible or communicated to data subjects directly.

---

### Q4: What legal basis has been documented for processing contact data collected via Hunter.io?

**What I need to know:** Whether a Legitimate Interest Assessment or any other GDPR Article 6 basis has been formally documented for collecting and processing third-party professional contact data.

**Why it matters:** This is the foundational GDPR question. Without a documented lawful basis, all downstream processing — the CRM records, outreach emails, and engagement tracking — rests on unlawful data collection. Legitimate Interest is the most plausible basis for B2B outreach, but it requires a documented balancing test to be legally valid.

**Provisional assumption:** No formal LIA exists. It is not referenced anywhere in the brief.

---

### Q5: Are data processing agreements in place with OpenAI and Anthropic, covering personal data passed through prompts?

**What I need to know:** Whether Lucas has actively signed DPAs with both providers, and whether the system is designed to avoid passing personal data through API calls where no such agreement is in place.

**Why it matters:** Both providers are US-based. If personal data — including contact names, email addresses, or message content — flows through API calls without a valid DPA and transfer mechanism, this constitutes a GDPR Chapter V violation independent of the Article 6 gap in Q4. Both providers offer DPAs, but they must be actively signed and applied.

**Provisional assumption:** DPAs are available from both providers but have likely not been formally reviewed or signed by Lucas.
