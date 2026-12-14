# AI Risk Assessment — LisboaServe (Fictional)

> **Portfolio sample only.** LisboaServe is a fictional Lisbon-based digital services company. All people, customers, volumes, systems and vendors in this assessment are invented for demonstration. No client, employer or real personal data is used, and this is not legal advice.

**Assessment owner:** AI Support Lead (fictional role)  
**Contributors:** Customer Support, Product, Engineering, Security, Privacy / DPO function  
**Status:** Sample pre-launch assessment — conditional go for low-risk uses only  
**Review cycle:** Before launch, after any material change, and at least every six months

## 1. Purpose and scope

LisboaServe wants to use AI to store and index customer data and to respond to online customer enquiries in Portuguese and English. This assessment covers five proposed uses:

1. **Storing and indexing** enquiry, ticket and account-context data, including embeddings in a vector store, so relevant history can be retrieved.
2. **Knowledge base retrieval** from approved help-centre and policy content.
3. **Drafting and sending responses** to online enquiries — automatically only for defined low-risk topics, otherwise as agent-reviewed drafts.
4. **Summarising tickets** for human agents and for case handover.
5. **Tagging** tickets by topic, sentiment and priority to support triage.

Out of scope for this launch: automated refunds, account closure, credit or eligibility decisions, employee monitoring, and training or fine-tuning models on customer conversations.

## 2. Roles and accountability

| Role | Responsibility in this sample |
| --- | --- |
| LisboaServe (controller) | Decides purposes and means; accountable under GDPR Article 5(2) |
| AI / support platform vendor (processor) | Processes data only on documented instructions under an Article 28 contract |
| Model and hosting sub-processors | Named in the sub-processor list; no use of customer data for their own purposes |
| DPO function | Advises on the DPIA, lawful basis, rights handling and residual risk |
| Support operations | Owns human escalation, quality sampling and agent training |
| Security | Owns access control, logging, vulnerability management and incident response |

## 3. Data map

| Data category | Examples | Why it is processed | Key risk |
| --- | --- | --- | --- |
| Identity and contact | Name, email, phone, account ID | Identify the customer and reply | Over-collection, wrong-customer disclosure |
| Enquiry content | Chat transcripts, emails, ticket text, attachments | Answer and resolve the enquiry | Free text may contain unexpected sensitive data |
| Account context | Plan, status, order and payment references mentioned by the customer | Give an accurate, relevant answer | Excessive retrieval beyond the enquiry |
| Technical data | IP address, device and browser data, timestamps, session IDs | Security, abuse prevention, troubleshooting | Tracking beyond the support purpose |
| AI-derived data | Embeddings, summaries, sentiment and priority tags, confidence scores | Retrieval, triage and quality control | Inferred data may be inaccurate or reveal more than intended |
| Possible special category data | Health, accessibility or other sensitive details volunteered by customers | Only where the customer provides it to resolve an enquiry | No general lawful basis or Article 9 condition for routine use |

Data flows in words: customer enquiry → support platform → redaction and minimisation layer → retrieval from the approved knowledge base and, where the customer is authenticated, the minimum account context → model generates a draft or low-risk reply → human review where required → reply to customer → transcript, summary, tags and audit log stored under the retention schedule.

## 4. Lawful basis and purpose limitation

- **Responding to an enquiry about an existing contract:** performance of a contract and/or legitimate interests, assessed and documented per use case rather than assumed for the whole system.
- **Storing and indexing history:** legitimate interests in continuity of support, balanced against customer expectations, with short retention and easy objection and erasure routes.
- **Security logging and abuse prevention:** legitimate interests, limited to what is necessary.
- **Training on customer conversations:** not covered by the support purpose. This is **off by default** and would need a separate purpose, lawful basis, transparency update and assessment.
- **Special category data volunteered by customers:** minimise, redact where possible, restrict access, and do not use it for tagging, profiling or training. Where it is needed to handle the enquiry, identify an Article 9 condition with DPO advice.

Each purpose is recorded separately in the RoPA so that storage, retrieval, automated replies, summarisation and tagging do not silently expand into new purposes.

## 5. EU AI Act classification

- A customer-facing chatbot that interacts directly with people is treated here as **likely limited-risk**, mainly triggering transparency duties: people must be informed that they are interacting with an AI system unless that is obvious from the context.
- Emotion or sentiment tagging is limited to ticket triage in this sample, must not be used to infer sensitive characteristics, and needs a specific check against prohibited and high-risk categories before any workplace or customer-profiling use.
- **High-risk triggers to reassess immediately:** use in eligibility for services or benefits, creditworthiness, employment, education access, biometric identification, or any decision with legal or similarly significant effect. Those uses are a **no-go** under this assessment.
- The company should confirm provider versus deployer obligations for its exact role, keep instructions and logs from the vendor, and monitor AI Act implementation timelines and Portuguese supervisory guidance.

## 6. Necessity and proportionality

- Could the same outcome be achieved with less data? Yes for general questions: answer from the public knowledge base without account access. Account context is retrieved only after authentication and only for account-specific enquiries.
- Is indexing all history necessary? No. Index a defined recent window, exclude attachments and sensitive fields by default, and expire embeddings with the source record.
- Is automated sending necessary? Only for narrow, low-risk, reversible topics such as opening hours, delivery status explanations and password-reset guidance. Everything else is drafted for a human.
- Are sentiment tags proportionate? Only as a triage aid with human override, never as a measure of a customer's worth, credibility or entitlement.

## 7. Transparency and human oversight

- Clear AI disclosure at the start of chat and in AI-sent emails, in Portuguese and English, with a visible route to a human agent.
- Privacy information explains what is stored and indexed, retention periods, vendors, transfers, rights, and that conversations are not used for training by default.
- Human approval is required for refunds, billing changes, account closure, complaints, vulnerable customers, legal threats, low-confidence answers, and any case where retrieved sources conflict.
- Agents can override tags, summaries and drafts, and overrides are sampled for quality rather than treated as agent error.
- A kill switch can pause automated sending while keeping human support running.

## 8. Accuracy, bias and language

- Ground replies in approved sources and show agents the sources used; if no reliable source is found, say so and escalate instead of improvising.
- Test in European Portuguese and English, including informal spelling, regional expressions and mixed-language messages, before launch and after model or prompt changes.
- Monitor answer accuracy, escalation and complaint rates by language and topic to detect unequal service quality; investigate gaps as a fairness issue, not only a quality issue.
- Never state a refund, deadline or policy commitment unless it is verified against the customer's account and current policy by the required human approval step.

## 9. Security and data leakage controls

- Customer and tenant isolation enforced in retrieval, so a query can only return records belonging to the authenticated customer or the agent's authorised queue.
- Role-based access, least privilege, multi-factor authentication, encryption in transit and at rest, secrets management, and audit logs for retrieval, exports and admin changes.
- Prompt-injection and data-exfiltration testing, including malicious attachments and instructions hidden in pasted text; retrieved content is treated as data, not as instructions.
- Redaction of payment card numbers, passwords and similar secrets before storage, indexing or model calls, with a warning to customers not to share them.
- Incident response covers personal data breaches, cross-customer leakage and harmful automated replies, including GDPR notification assessment and customer communication templates.

## 10. Processors and international transfers

- Article 28 data processing agreement, confidentiality, security measures, sub-processor notice and objection rights, audit and deletion assistance.
- Prefer EEA hosting. For any transfer outside the EEA, document the transfer mechanism (for example adequacy, or standard contractual clauses with a transfer impact assessment), minimise data transferred, and record it in the RoPA and privacy information.
- Contractually prohibit the vendor and sub-processors from training on LisboaServe customer data or using it for their own purposes.

## 11. Retention

| Record | Sample retention |
| --- | --- |
| Chat transcripts and ticket content | 12 months after closure, then deletion or anonymisation |
| Embeddings and search index entries | Deleted with the source record; no longer than the transcript |
| AI drafts not sent | 90 days for quality review |
| Audit and security logs | 12 months, access restricted |
| Backups | Rolling 35 days; deletions re-applied on restore |

Retention is enforced by automated jobs with exception reports, not by policy alone.

## 12. Data subject rights, including DSAR and erasure

- Verify identity proportionately, then search the support platform, knowledge and vector indexes, email, summaries, tags, logs and vendor systems.
- Provide transcripts and AI-derived data about the person, explain automated tagging and any automated reply logic in meaningful terms, and redact other people's data.
- Erasure must propagate to live records, embeddings, caches and vendor copies, with backups handled through the restore-and-redelete process.
- Track the GDPR response deadline, record exemptions relied on, and test the process with a fictional DSAR before launch.

## 13. Residual risk and decision

With the controls in `controls-and-action-plan.md` implemented and evidenced, residual risk for low-risk enquiries, agent-reviewed drafts, summarisation and tagging is assessed as **medium-low and acceptable for a phased launch**. Residual risk remains **high** for automated financial or eligibility decisions and for training on customer data, so those uses are **not approved**.

**DPO advice (sample placeholder):** proceed only with the phased scope, complete the DPIA record and RoPA entries, evidence deletion across the vector store, and report monitoring metrics to the privacy and AI governance group monthly for the first quarter.

## 14. Review triggers

Reassess before: a new purpose or data category; automated sending for new topics; a new vendor, model or hosting region; training on customer data; sentiment or priority tags affecting service levels; a serious incident or complaint pattern; or relevant GDPR, Portuguese or EU AI Act guidance changes.

## Author

**Chinonso Nwachukwu** — AI Support | Data Protection | AI Governance | CIPP/E  
LinkedIn: https://www.linkedin.com/in/chinonso-nwachukwu-ai/
