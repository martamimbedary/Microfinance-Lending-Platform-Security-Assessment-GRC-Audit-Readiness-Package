# 03 — Governance Decision Log

This log records material scoping, risk, and governance decisions made during the Microfinance Lending Platform Security Assessment GRC readiness package (Ezitech Case Study `CS-501`).

---

## Decision Entry `DL-001`: Staging-Copy-Only Testing vs. Production Testing

| Attribute | Details |
| :--- | :--- |
| **Decision ID** | `DL-001` |
| **Date** | 20 December 2026 *(pre-testing)* |
| **Status** | **Accepted** |
| **Decision Owner** | Md Ashikur Rahman (Cyber Security Intern — GRC & Testing Lead) |
| **Related Documents** | [`01-scope-and-authorisation.md`](01-scope-and-authorisation.md) (`GRC-AUTH-001`), [`02-test-plan.md`](02-test-plan.md) (`GRC-TP-001`) |
| **ISO/IEC 27001:2022 References** | Clause 6.1.2 (*Risk assessment*), Clause 6.1.3 (*Risk treatment*), Annex A.5.34 (*Privacy and protection of PII*), Annex A.8.31 (*Separation of development, test and production environments*), Annex A.8.33 (*Test information*), Annex A.8.34 (*Protection of information systems during audit testing*) |

### Context
Following a competitor security breach, the board of the fictional microfinance lender (40,000 borrowers, web platform + Android app) requested its first-ever security assessment. Because this is an inaugural assessment with no prior baseline testing or mature incident-response playbook, leadership must choose whether active security tests should run against:
1. **Option A — Production environment** serving live borrowers, or
2. **Option B — Isolated staging copy** populated strictly with synthetic sample data (simulated in this project via local **OWASP Juice Shop** and **PortSwigger Web Security Academy** free labs).

### Decision
**Choose Option B: Staging-Copy-Only testing (with synthetic sample data only).** Direct security testing against the production environment is prohibited for this initial engagement.

### Trade-Off Analysis

| Dimension | Option A: Production Testing | Option B: Staging-Copy-Only Testing *(Selected)* |
| :--- | :--- | :--- |
| **Risk of Exposing Borrower Data / PII** | **High** — Even careful IDOR, injection, or API tests risk inadvertently reading, caching, or logging real financial/PII records for 40,000 borrowers (`Annex A.5.34` breach exposure). | **Eliminated** — Only synthetic, self-generated sample accounts exist in staging/lab (`Annex A.8.33`). |
| **Risk of Service Disruption / Outage** | **High** — A lending platform without prior security testing may have fragile queries or endpoints that crash, lock borrower accounts, or corrupt loan states (`Annex A.8.34`). | **Low / Contained** — Any unexpected behavior affects only the disposable staging copy; borrowers remain unaffected. |
| **Risk of Missing Production-Only Issues** | **Low** — Directly observes live cloud config, WAF rules, TLS certificates, secrets in live env vars, and true production traffic behavior. | **Moderate (Accepted Residual Risk)** — May miss production-only drift such as misconfigured live firewalls, live secret injection, production TLS/header differences, or real-data volume issues. |
| **Legal / Regulatory Exposure** | **High** — Unauthorized/unbounded impact on regulated microfinance data could trigger privacy notification duties or audit findings. | **Low** — Fully compliant with `Annex A.5.31` and `A.5.34` and safe for pre-remediation baselining. |

### Reasoning
1. **Borrower Trust & Financial Impact Come First:** For a microfinance lender serving 40,000 borrowers, accidentally exposing personal loan records or causing loan-repayment downtime during its very first security test would create severe harm that mirrors the competitor breach the board is trying to prevent.
2. **Environment Separation Requirement (`ISO/IEC 27001:2022 Annex A.8.31`):** Standard GRC practice prohibits pointing active exploratory tests at live production systems before basic controls are mapped, verified, and remediated.
3. **Proportional First Assessment:** Because the platform has **never** been assessed, staging-copy testing will uncover the highest-value structural flaws (broken auth/session, IDOR, injection, committed secrets, logging gaps, and API exposure) without risking live operations.

### Mitigating the Accepted Residual Risk (Production-Only Issues)
Because staging-only testing accepts the residual risk of missing **production-only configuration drift**, the following compensating controls will be documented and handed over in Tasks 2, 3, and 5 for the four-person engineering team:
- **Configuration Parity Check:** Maintain Infrastructure-as-Code / config diffs comparing staging vs. production TLS settings, security headers, CORS policies, and rate limits (`Annex A.8.9`, `A.8.31`).
- **Read-Only Production Verification (Post-Remediation):** Once staging findings are patched and a rollback plan is tested, run strictly passive, non-destructive checks (TLS/header inspection, log monitoring review) against production under a separate signed change-management approval (`Annex A.8.32`, `A.8.34`).
- **Risk Register Tracking:** Track *"Production-only configuration drift not tested in Task 1–4 staging assessment"* as an explicit residual risk item in the Task 3 Risk Register.

---

*Decision Log Maintained Under ISO/IEC 27001:2022 Clause 6.1.2 / 6.1.3 & Annex A.5.33.*

---

## Decision Entry `DL-002`: Attacker-Gain Risk Ranking & Formal Risk Acceptances

| Attribute | Details |
| :--- | :--- |
| **Decision ID** | `DL-002` |
| **Date** | 25 December 2026 |
| **Status** | **Accepted** |
| **Decision Owner** | Md Ashikur Rahman (Cyber Security Intern — GRC & Testing Lead) |
| **Related Documents** | [`04-control-mapping-matrix.md`](04-control-mapping-matrix.md) (`GRC-CMM-001`), [`05-risk-register.md`](05-risk-register.md) (`GRC-RR-001`) |
| **ISO/IEC 27001:2022 & NIST References** | ISO 27001 Clause 6.1.2, Clause 6.1.3; NIST CSF 2.0 `ID.RA`, `GV.RM` |

### Context
Translating the **17** `Missing` (`8`) and `Partial` (`9`) controls from `GRC-CMM-001` into a prioritized remediation queue requires choosing a ranking method that fits a **4-developer microfinance lender with 40,000 borrowers** and no dedicated security engineer.

### Decision
1. **Rank by Attacker Gain, Not Scanner Severity:** Order every risk in [`05-risk-register.md`](05-risk-register.md) by what a real attacker walks away with (Tier 1 full-platform/funds control → Tier 2 bulk PII extraction → Tier 3 account takeover/scraping → Tier 4 blindness/drift/regression), rather than generic CVSS scores.
2. **Formally Accept Two Bounded Risks:** Because the four-person team cannot fix every gap simultaneously while shipping features, formally accept:
   - **`R-18` (`DL-001`):** Production-only configuration drift not tested in staging (**Review:** `31 March 2027`).
   - **`R-17` (`CM-09`):** Deferred automated DAST / CI injection pipeline for 90 days while patching Tier 1–2 live flaws first (**Review:** `07 April 2027`).

### Reasoning
- A microfinance breach (national IDs, bank details, repayment history) follows **attacker gain** (e.g., horizontal IDOR or leaked DB keys), not scanner noise.
- Recording time-bound acceptances with compensating controls and review dates satisfies **ISO/IEC 27001:2022 Clause 6.1.3** and prevents silent risk neglect.

---

## Decision Entry `DL-003`: 25% Sprint Capacity Cap for Security Remediation

| Attribute | Details |
| :--- | :--- |
| **Decision ID** | `DL-003` |
| **Date** | 26 December 2026 |
| **Status** | **Accepted** |
| **Decision Owner** | Md Ashikur Rahman (Cyber Security Intern — GRC & Testing Lead) |
| **Related Documents** | [`07-developer-backlog.md`](07-developer-backlog.md) (`GRC-BL-001`), [`policies/04-secure-sdlc-policy.md`](../policies/04-secure-sdlc-policy.md) |
| **ISO/IEC 27001:2022 & NIST References** | ISO 27001 Clause 6.1.3; NIST CSF 2.0 `GV.RM`, `ID.IM` |

### Context
The risk register surfaced **16 open `Mitigate` risks** totaling **25.0 dev-days** of engineering work. Assigning all 25 days to a single 2-week sprint (4 developers × 10 days = **40 dev-days**) would consume 62.5% of total capacity and stall borrower-facing product releases.

### Decision
**Cap security remediation at ~25% of one 2-week sprint (`10 dev-days` max).**
- **This Sprint (`SEC-01`–`SEC-05`):** **9.5 dev-days** (23.8%) closing Tier 1 + top Tier 2 risks (`R-01`–`R-05`).
- **Next Quarter (`SEC-06`–`SEC-16`):** **15.5 dev-days** spread across Q1 sprints at the same steady pace.

### Trade-Off & Reasoning
- Lower-rank risks (`R-06`–`R-16`, including `F-01`) remain open slightly longer (**accepted temporary delay**), in exchange for **zero product freeze** and higher-quality peer-reviewed fixes on the five risks with the greatest borrower impact.

---

## Decision Entry `DL-004`: Static Zero-Build GitHub Pages Handover Site

| Attribute | Details |
| :--- | :--- |
| **Decision ID** | `DL-004` |
| **Date** | 29 December 2026 |
| **Status** | **Accepted** |
| **Decision Owner** | Md Ashikur Rahman (Cyber Security Intern — GRC & Testing Lead) |
| **Related Documents** | [`index.html`](../index.html), [`README.md`](../README.md), [`08-board-executive-summary.md`](08-board-executive-summary.md) |
| **ISO/IEC 27001:2022 & NIST References** | ISO 27001 Annex A.5.37; NIST CSF 2.0 `GV.OC`, `GV.RM` |

### Context
The final client handover must publish seamlessly on **GitHub Pages** so a board member, auditor, or developer can open every deliverable from a browser with zero setup.

### Decision
Use a **single static, zero-build `index.html`** (paired with `.nojekyll`) using pure HTML/CSS and verified relative links directly to every Markdown, CSV, and `.txt` evidence file—rather than introducing a Node/Jekyll/React static site generator.

### Trade-Off & Reasoning
- No external build pipelines, broken dependencies, or theme version drift; any stranger can double-click `index.html` locally or deploy straight from `main` (`/ root`) on GitHub Pages in seconds.
