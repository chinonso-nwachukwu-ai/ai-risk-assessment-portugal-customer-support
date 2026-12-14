# Risk Register — LisboaServe AI Customer Support (Fictional)

> **Portfolio sample only.** LisboaServe and all scenarios below are fictional. No client, employer or real personal data is used.

## Scoring method

- **Likelihood:** 1 rare, 2 unlikely, 3 possible, 4 likely, 5 almost certain.
- **Impact:** 1 minimal, 2 minor, 3 moderate, 4 major, 5 severe (serious harm, regulatory action or loss of trust).
- **Score:** likelihood × impact. 1–4 low, 5–9 medium, 10–16 high, 17–25 very high.
- **Inherent** means before the planned controls in this project. **Residual** means after those controls are implemented and evidenced.

## Register

| ID | Risk | L | I | Inherent | Key controls | Owner | Residual |
| --- | --- | ---: | ---: | --- | --- | --- | --- |
| R01 | No clear lawful basis, or purpose creep from support into marketing or training | 4 | 4 | 16 High | Purpose-by-purpose lawful basis record, RoPA entries, no training by default, change control | Privacy / DPO | 2 × 4 = 8 Medium |
| R02 | Excessive retention of transcripts, embeddings, drafts and logs | 4 | 3 | 12 High | Retention schedule, automated deletion, exception reports, backup restore-and-redelete | Support Operations | 2 × 3 = 6 Medium |
| R03 | Customer data used to train models without a separate basis or transparency | 3 | 5 | 15 High | Contractual and technical no-training default, vendor settings evidence, separate assessment gate | AI Support Lead | 1 × 5 = 5 Medium |
| R04 | Cross-customer data leakage through retrieval or vector search | 3 | 5 | 15 High | Tenant and customer isolation, authenticated retrieval, access tests, audit logs, kill switch | Engineering / Security | 1 × 5 = 5 Medium |
| R05 | Prompt injection or malicious attachments exfiltrate data or override instructions | 4 | 4 | 16 High | Treat retrieved content as data, input filtering, tool allow-listing, red-team testing, output checks | Security | 2 × 4 = 8 Medium |
| R06 | Hallucinated refund, policy or deadline commitments | 4 | 4 | 16 High | Grounded answers from approved sources, confidence thresholds, human approval for money and policy exceptions | Support Operations | 2 × 3 = 6 Medium |
| R07 | Bias or poorer service in Portuguese versus English, or for particular customer groups | 3 | 4 | 12 High | Bilingual test sets, accuracy and complaint monitoring by language and topic, human override | AI Support Lead | 2 × 3 = 6 Medium |
| R08 | Automated decisions with legal or similarly significant effect, such as refunds, closure or eligibility | 3 | 5 | 15 High | No-go scope, human decision-maker, Article 22 and AI Act reassessment gate | Product / Privacy | 1 × 5 = 5 Medium |
| R09 | DSAR or erasure misses vector indexes, summaries, caches, vendor copies or backups | 4 | 4 | 16 High | Data map, tested DSAR and erasure runbook, vendor deletion evidence, deadline tracking | Privacy / DPO | 2 × 3 = 6 Medium |
| R10 | Processor or sub-processor transfers data outside the EEA without a valid mechanism | 3 | 4 | 12 High | EEA hosting preference, Article 28 DPA, SCCs and transfer impact assessment where needed, sub-processor notice | Privacy / Procurement | 1 × 4 = 4 Low |
| R11 | Weak access control or excessive agent and admin access to stored customer data | 3 | 5 | 15 High | Least privilege, role-based access, MFA, joiner-mover-leaver process, access reviews and logs | Security | 1 × 5 = 5 Medium |
| R12 | Customers do not realise they are dealing with AI, or cannot reach a human | 4 | 3 | 12 High | Clear AI disclosure in Portuguese and English, visible human escalation, privacy information | Support Operations | 1 × 3 = 3 Low |
| R13 | Human over-reliance: agents accept drafts, summaries or tags without checking | 4 | 3 | 12 High | Agent training, source display, sampling, override without penalty, quality metrics | Support Operations | 2 × 3 = 6 Medium |
| R14 | Special category or secret data volunteered in free text is stored, indexed or reused | 4 | 4 | 16 High | Customer warnings, redaction before storage and indexing, restricted access, no tagging or training use | Privacy / Engineering | 2 × 3 = 6 Medium |

## Risk appetite and escalation

- No residual **high** or **very high** risk may launch. The accountable owner must accept each residual medium risk in writing, with a review date.
- Any confirmed cross-customer leakage, automated financial commitment, or use of customer data for training is a stop-and-escalate event: pause automated sending, preserve logs, and assess breach and customer-notification duties.
- Scores are reviewed monthly for the first quarter after launch, then quarterly, and immediately after an incident, vendor or model change, or new use case.

## Author

**Chinonso Nwachukwu** — AI Support | Data Protection | AI Governance | CIPP/E  
LinkedIn: https://www.linkedin.com/in/chinonso-nwachukwu-ai/
