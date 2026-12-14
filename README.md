# AI Risk Assessment — Customer Support in Portugal

A sample AI risk assessment for **LisboaServe**, a fictional Lisbon-based digital services company that wants to use AI to store and index customer data and to respond to online customer enquiries in Portuguese and English.

> **Portfolio sample only.** LisboaServe, its customers, systems and data are fictional. This project contains no client, employer or real personal data, and it is not legal advice.

## The project in one view

LisboaServe's support team handles enquiries by web chat, email and a help centre. The company is considering an AI assistant that would:

- store and index customer enquiry data so previous cases can be retrieved;
- search an approved knowledge base and retrieve relevant account and case context;
- draft, and for low-risk topics send, replies to online enquiries;
- summarise support tickets for human agents; and
- tag tickets by topic, sentiment and priority.

This assessment asks a practical question: **which of those uses can launch safely, under what controls, and which should not launch yet?**

## Decision summary

| Use | Decision |
| --- | --- |
| General product and service questions, with clear AI disclosure and human escalation | **Conditional go** |
| AI-drafted replies reviewed and sent by a human agent | **Conditional go** |
| Ticket summarisation and priority tagging with human override | **Conditional go** |
| Automated refunds, account closure, eligibility or other decisions with legal or similarly significant effect | **No-go for now** |
| Training models on customer conversations | **No-go by default**; separate assessment and lawful basis required |

The conditions are purpose limitation, data minimisation, short and enforced retention, tenant and customer isolation, no training on customer data by default, human approval thresholds, audit logs, vendor controls, and a tested process for data subject rights across live systems, vector indexes and backups.

## Frameworks used

- **GDPR** and Portuguese data protection law in general terms, including accountability, lawful basis, transparency, data subject rights, records of processing (RoPA), processors and international transfers.
- **EU AI Act**: a customer-facing chatbot is assessed here as likely limited-risk for transparency purposes, with explicit checks for high-risk triggers if the use expands into eligibility, employment, education, credit or other regulated decisions.
- **ISO/IEC 27001 and 27701 style controls** for information security and privacy management.
- **NIST AI Risk Management Framework style mapping** — Govern, Map, Measure, Manage — used as an organising lens, not as a certification claim.

## Files in this project

- [`ai-risk-assessment.md`](ai-risk-assessment.md) — the full assessment: scope, data map, lawful basis, AI Act classification, necessity and proportionality, rights, transfers, and residual risk.
- [`risk-register.md`](risk-register.md) — scored risks with inherent and residual ratings, controls and owners.
- [`controls-and-action-plan.md`](controls-and-action-plan.md) — launch controls, owners, evidence, monitoring metrics and review triggers.

## What good looks like before launch

1. Customers are told, before or at the start of the interaction, that they are dealing with AI and how to reach a person.
2. The assistant only retrieves the minimum account and case data needed for that enquiry, and can never surface another customer's data.
3. Human agents approve anything involving money, account changes, complaints, vulnerability, or uncertainty.
4. Conversations, embeddings and logs have defined retention periods and a tested deletion route.
5. Accuracy, bias, escalation and complaint rates are monitored in Portuguese and English, with a kill switch and incident process.

## Author

**Chinonso Nwachukwu** — AI Support | Data Protection | AI Governance | CIPP/E

LinkedIn: https://www.linkedin.com/in/chinonso-nwachukwu-ai/

Sample DPIA and AI impact assessment for a fictional customer support chatbot, covering GDPR, DSAR, RoPA and responsible AI controls.
