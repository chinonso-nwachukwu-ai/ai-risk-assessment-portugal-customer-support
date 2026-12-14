# Controls and Action Plan — LisboaServe AI Customer Support (Fictional)

> **Portfolio sample only.** LisboaServe and all actions below are fictional. No client, employer or real personal data is used.

This plan turns the assessment in `ai-risk-assessment.md` and the scores in `risk-register.md` into launch gates. **No gate, no launch** for the use it protects.

## Launch gates

### Privacy and data protection

- [ ] Lawful basis recorded for each purpose: enquiry handling, storage and indexing, automated replies, summarisation, tagging and security logging. **Owner:** Privacy / DPO. **Evidence:** assessment sign-off.
- [ ] DPIA completed and DPO advice recorded; residual risks accepted by a named accountable owner. **Owner:** AI Support Lead.
- [ ] RoPA entries created for each purpose, including categories, recipients, transfers, retention and security measures. **Owner:** Privacy.
- [ ] Privacy information updated in Portuguese and English, including AI disclosure, indexing, retention, vendors, transfers and rights. **Owner:** Privacy / Support Operations.
- [ ] No training on customer conversations: contract clause, vendor setting and technical configuration all evidenced. **Owner:** AI Support Lead.
- [ ] Retention schedule automated for transcripts, embeddings, drafts, tags, logs and backups, with exception reporting. **Owner:** Engineering.
- [ ] DSAR, objection and erasure runbook tested end to end, including vector store, caches, vendor copies and backup restore-and-redelete. **Owner:** Privacy.
- [ ] Special category and secret-data redaction tested before storage, indexing and model calls. **Owner:** Engineering / Privacy.

### AI safety and quality

- [ ] Approved knowledge sources only; replies grounded in retrieved sources, with escalation when no reliable source exists. **Owner:** Support Operations.
- [ ] Automated sending limited to an allow-list of low-risk topics; human approval for money, account changes, complaints, vulnerability, legal issues and low confidence. **Owner:** Support Operations.
- [ ] European Portuguese and English test sets passed, including informal and mixed-language enquiries. **Owner:** AI Support Lead.
- [ ] Bias and language-quality checks completed; sentiment and priority tags cannot reduce a customer's service entitlement. **Owner:** AI Support Lead.
- [ ] EU AI Act classification recorded, transparency duties implemented, and high-risk triggers listed as reassessment gates. **Owner:** Privacy / Product.
- [ ] Kill switch tested: automated sending can pause without taking human support offline. **Owner:** Engineering.

### Security

- [ ] Customer and tenant isolation tested in retrieval and vector search, including negative tests with another customer's identifiers. **Owner:** Security / Engineering.
- [ ] Role-based access, least privilege, MFA, encryption in transit and at rest, and audit logs for retrieval, export and admin activity. **Owner:** Security.
- [ ] Prompt-injection, malicious attachment and data-exfiltration tests passed; retrieved content treated as data, not instructions. **Owner:** Security.
- [ ] Access reviews and joiner-mover-leaver process in place for agents, admins and vendor support access. **Owner:** Security.

### Vendors and transfers

- [ ] Article 28 DPA signed, sub-processors listed with notice and objection rights, deletion and audit assistance agreed. **Owner:** Procurement / Privacy.
- [ ] Hosting regions confirmed; EEA preferred. Any non-EEA transfer has a documented mechanism and transfer impact assessment. **Owner:** Privacy.
- [ ] Vendor prohibited from using customer data for its own purposes or model training. **Owner:** Procurement.

### Support operations

- [ ] Agents trained on AI limits, source checking, overrides, escalation and vulnerable-customer handling. **Owner:** Support Operations.
- [ ] Visible human escalation in chat and email, in Portuguese and English. **Owner:** Support Operations.
- [ ] Quality sampling plan for drafts, summaries, tags and automated replies, with feedback into prompts and knowledge content. **Owner:** Support Operations.
- [ ] Incident process covers cross-customer leakage, harmful replies and personal data breaches, including notification assessment. **Owner:** Security / Privacy.

## Phased rollout

| Phase | Scope | Exit criteria |
| --- | --- | --- |
| 0. Internal pilot | Agent-only drafts and summaries on fictional and consented test cases | Accuracy, redaction, isolation and DSAR tests passed |
| 1. Limited live | Automated replies for low-risk topics; everything else human-reviewed | Four weeks of metrics within thresholds; no serious incidents |
| 2. Expand carefully | Additional low-risk topics only, one at a time | Fresh risk review per topic; language parity maintained |
| Not approved | Automated refunds, account closure, eligibility decisions, training on customer data | Separate assessment, lawful basis and governance approval required |

## Monitoring metrics

Report monthly for the first quarter, then quarterly, to the privacy and AI governance group:

- Answer accuracy and hallucination rate from sampled conversations, by language and topic.
- Escalation rate, human override rate and reasons for override.
- Complaints mentioning AI, wrong information or inability to reach a human.
- Cross-customer retrieval attempts blocked, prompt-injection detections and security incidents.
- DSAR and erasure volumes, completion times and any missed systems.
- Retention deletion job success and exceptions; vendor and sub-processor changes.
- Sentiment and priority tag accuracy, and whether tags correlate with slower service for any group.

Suggested stop thresholds: any confirmed cross-customer disclosure; any automated financial commitment outside the allow-list; a sustained accuracy gap between Portuguese and English; or deletion jobs failing for more than one cycle.

## Framework mapping (style only)

| Lens | How it is used here |
| --- | --- |
| GDPR and Portuguese data protection law | Lawful basis, transparency, rights, RoPA, DPIA, processors, transfers and breach duties |
| EU AI Act | Limited-risk transparency assessment for the chatbot, with high-risk trigger gates |
| ISO/IEC 27001 / 27701 style | Access control, logging, supplier management, privacy controls and continual improvement |
| NIST AI RMF style | Govern: owners and gates. Map: context and data map. Measure: testing and metrics. Manage: phased rollout, incidents and review |

## Review triggers

Reassess before any new purpose, topic for automated sending, vendor, model, hosting region or data category; before training on customer data; if tags begin to affect service levels; after a serious incident or complaint pattern; and when GDPR, Portuguese or EU AI Act guidance materially changes.

## Author

**Chinonso Nwachukwu** — AI Support | Data Protection | AI Governance | CIPP/E  
LinkedIn: https://www.linkedin.com/in/chinonso-nwachukwu-ai/
