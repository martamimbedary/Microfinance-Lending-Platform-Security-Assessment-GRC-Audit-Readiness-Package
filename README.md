# Microfinance Lending Platform Security Assessment — GRC Audit Readiness Package

**Standard Alignment:** ISO/IEC 27001:2022 & NIST CSF 2.0\
**Client / Case Study:** Ezitech (Industry Case Study CS-501 — Fictional Microfinance Lender)\
**Assessor (Intern):** Md Ashikur Rahman\
**Document Date:** 25 December 2026\
**Assessment Window:** 13 December 2026 – 07 January 2027 *(25 days)*\
**Current Milestone:** Task 3 — Risk Register Ranked by Attacker Gain (with Treatment Decisions)

---

## Executive Overview

This repository houses the Governance, Risk, and Compliance (GRC) audit readiness package for a **fictional microfinance lender** serving 40,000 borrowers via a web platform and Android mobile application. Following a competitor breach, the board requested a first-ever security assessment structured so a four-person engineering team can remediate findings while continuing to ship features.

Core governance documents completed so far:

- [`docs/01-scope-and-authorisation.md`](./docs/01-scope-and-authorisation.md) — Dated Scope & Authorisation Statement, Rules of Engagement, ISO/IEC 27001:2022 control alignment, Lab-Only confirmation, and pre-testing sign-off block.
- [`docs/02-test-plan.md`](./docs/02-test-plan.md) — Structured Test Plan mapping all six core modules to planned tests, expected evidence, lab environments, and ISO/IEC 27001:2022 Annex A controls.
- [`docs/03-decision-log.md`](./docs/03-decision-log.md) — Architecture & Governance Decision Log (`DL-001` staging-only testing vs. production; `DL-002` attacker-gain ranking & formal risk acceptances).
- [`docs/04-control-mapping-matrix.md`](./docs/04-control-mapping-matrix.md) — ISO/IEC 27001:2022 Annex A & NIST CSF 2.0 Control Mapping Matrix linking all six core modules to sensitive data touched, current-state ratings (`Present` / `Partial` / `Missing`), and named evidence artefacts.
- [`docs/05-risk-register.md`](./docs/05-risk-register.md) *(+* [`05-risk-register.csv`](./docs/05-risk-register.csv)*)* — Attacker-Gain Risk Register (`R-01`–`R-18`) turning every `Missing`/`Partial` control gap plus the `DL-001` residual risk into a ranked treatment plan with two formally accepted risks and review dates.

---

## Dated Scope and Authorisation Statement *(Pre-Testing)*

**Effective Date:** 20 December 2026\
**Authorisation Status:** Authorised strictly for **isolated staging-copy / local lab simulation** only.

### In-Scope Modules (Six Core Modules)

All assessment activities are restricted to the following six core application modules:

1. **Authentication & Session Management (**`MOD-01`**):** Login flows, session token lifecycle, password reset, MFA handling, and logout invalidation.
2. **Authorisation & IDOR (**`MOD-02`**):** Role-based access control (RBAC), horizontal and vertical privilege boundaries, and object-level access on borrower/loan records.
3. **Injection (**`MOD-03`**):** Input validation and sanitisation against SQL injection, cross-site scripting (XSS), command injection, and template/API injection.
4. **Secrets & Git History (**`MOD-04`**):** Source code repositories, commit history, configuration files, environment templates, and build pipelines for exposed credentials or keys.
5. **Logging & Monitoring (**`MOD-05`**):** Security event logging, authentication/transaction audit trails, log integrity, and absence of sensitive PII/secrets in logs.
6. **Mobile API (**`MOD-06`**):** REST/JSON API endpoints consumed by the Android client, token handling, transport security, rate limiting, and API-level authorisation.

### Out-of-Scope Items

The following assets and activities are explicitly **excluded** from this assessment:

- **Production systems and live databases** serving real or simulated production traffic
- **Real borrower data / personally identifiable information (PII)** of any kind
- **Third-party SaaS, payment gateways, SMS/OTP providers, and cloud provider control planes** not owned by the tester
- **Physical premises, hardware devices, and corporate offices**
- **Social engineering, phishing, pretexting, and insider-threat exercises**
- **Destructive or availability-impacting tests** (DoS/DDoS, load/stress flooding, data wiping, irreversible schema/record modification)

### Mandatory Operational Rules

- **Staging-Copy-Only Rule (ISO/IEC 27001:2022 A.8.31 & A.8.34):** Testing is strictly limited to an isolated staging copy replica. Live production infrastructure is never targeted, probed, or scanned.
- **No-Destructive-Test Rule (ISO/IEC 27001:2022 A.8.34):** All verification steps must be non-destructive, reversible, and designed to preserve environment stability and integrity.
- **Own-Lab & Sample-Data Confirmation (ISO/IEC 27001:2022 A.5.34 & A.8.33):** All hands-on testing is executed exclusively inside the intern's own isolated local lab or free legal practice platforms (**OWASP Juice Shop** running locally and **PortSwigger Web Security Academy** free labs) using **synthetic, self-generated sample data only** — **never** against a real company system, live server, or real user data.

---

## How Attacker-Gain Ranking Works & How a Developer Reads the Risk Register

The risk register in `docs/05-risk-register.md` (and spreadsheet export `docs/05-risk-register.csv`) pulls all **17** `Missing` (`8`) and `Partial` (`9`) controls from `docs/04-control-mapping-matrix.md` plus the **1** staging-only residual risk from `DL-001` (**18 risks total**).

### Why Rank by Attacker Gain Instead of Scanner Severity?

Generic scanners rank findings by technical CVSS scores without knowing what business data sits behind a route. For a microfinance lender holding **40,000 borrowers' national IDs, bank details, and repayment histories**, risks are sorted strictly from **Rank 1 (highest real-world attacker gain)** to **Rank 18 (lowest direct gain)**:

1. **Tier 1 — Full Platform & Fraud Control (**`R-01`**–**`R-03`**):** Leaked DB/payment keys, SQL injection, and missing privileged-access checks give an attacker all 40,000 records or direct loan-disbursement control.
2. **Tier 2 — Bulk Borrower Data Extraction (**`R-04`**–**`R-08`**):** Horizontal IDOR, Mobile API BOLA, missing backend RBAC, unredacted PII in logs, and staging-to-prod secret overlap expose borrower financial data at scale.
3. **Tier 3 — Account Takeover & Scraping Enablers (**`R-09`**–**`R-13`**):** Weak logins, reset/logout flaws, cookie/JWT issues, missing XSS/CSP, and unthrottled APIs enable targeted takeovers or faster scraping.
4. **Tier 4 — Blindness, Drift & Regression Risk (**`R-14`**–**`R-18`**):** Branch protection gaps, missing alerts/logs, deferred CI scanning (`R-17`), and staging-only production drift (`R-18`).

### How a Developer Reads and Uses the Register

- **Start at the top, not by module:** Pick the lowest-numbered `Mitigate` row (`R-01` → `R-16`) assigned to your role (`Backend Lead`, `Backend Dev A/B`, `Mobile / API Dev`, `Frontend / Web Dev`, or `Tech Lead`).
- **Read** `Asset at Stake` **+** `Attacker Path` **first:** That tells you *why* the fix matters and what exact endpoint/data boundary to test before opening a PR.
- **Check** `Source (CM / DL)` **and** `Treatment Reasoning`**:** Jump directly to the matching `CM-XX` row in `docs/04-control-mapping-matrix.md` and `TP-XX` test in `docs/02-test-plan.md` to know what evidence closes the ticket.
- **Respect** `Accept` **rows and their review dates:** `R-17` (automated DAST pipeline, review **07 Apr 2027**) and `R-18` (production-only config drift per `DL-001`, review **31 Mar 2027**) are intentionally deferred with compensating controls so the 4-person team stays focused on Tier 1–2 fixes while shipping features.

---

## How the Control Mapping Matrix Was Built

The matrix in `docs/04-control-mapping-matrix.md` was built in three steps:

1. **Started from the data at risk:** For each of the six core modules (`MOD-01`–`MOD-06`), I listed the sensitive lending data it touches (**national ID numbers**, **bank details**, and **repayment history**).
2. **Selected only high-impact controls:** Mapped **3 practical controls per module** (**18 total**) to **ISO/IEC 27001:2022 Annex A** IDs and **NIST CSF 2.0** references.
3. **Rated current state honestly and named evidence:** Rated `Present` **(1)**, `Partial` **(9)**, or `Missing` **(8)** and paired each row with its planned `evidence/<module-id>/` artefact for Task 4.

---

## Key Governance References

| Requirement | Standard Reference | Repository Artifact |
| --- | --- | --- |
| Pre-testing scope & rules of engagement | ISO 27001 Clause 4.3, Annex A.5.37, A.8.34 | `docs/01-scope-and-authorisation.md` |
| Environment separation & staging-only rule | ISO 27001 Annex A.8.31 | `docs/01-scope-and-authorisation.md`, `docs/03-decision-log.md` |
| Protection of PII & synthetic test data | ISO 27001 Annex A.5.34, A.8.33; NIST `PR.DS-01` | `docs/01-scope-and-authorisation.md`, `docs/03-decision-log.md` |
| Security testing plan & evidence targets | ISO 27001 Annex A.8.29, A.8.8; NIST `ID.RA-01` | `docs/02-test-plan.md` |
| Documented trade-offs & risk rationale | ISO 27001 Clause 6.1.2, Clause 6.1.3 | `docs/03-decision-log.md` (`DL-001`, `DL-002`) |
| Control mapping & evidence backbone | ISO 27001 Annex A; NIST CSF 2.0 (`PR`, `DE`, `ID`) | `docs/04-control-mapping-matrix.md` |
| Attacker-gain risk register & acceptances | ISO 27001 Clauses 6.1.2–6.1.3; NIST CSF 2.0 `ID.RA`, `GV.RM` | `docs/05-risk-register.md`, `docs/05-risk-register.csv` |

---

## Repository Structure

```text
.
├── README.md
└── docs/
    ├── 01-scope-and-authorisation.md
    ├── 02-test-plan.md
    ├── 03-decision-log.md
    ├── 04-control-mapping-matrix.md
    ├── 05-risk-register.md
    └── 05-risk-register.csv
```

---

## Pre-Testing Sign-Off Summary

| Role | Name | Signature / Acknowledgement | Date |
| --- | --- | --- | --- |
| Tester | Md Ashikur Rahman | *Signed: Md Ashikur Rahman* | 20 December 2026 |

*(Full sign-off block and formal Rules of Engagement are recorded in* `docs/01-scope-and-authorisation.md`*.)*

---

## Roadmap (6-Task GRC Package)

| \# | Task | Duration | Status |
| --- | --- | --- | --- |
| 1 | Scope, authorisation and test plan for the fictional lender's staging copy | 3 days | Completed |
| 2 | Control mapping matrix: ISO 27001 Annex A and NIST CSF to the six modules | 4 days | Completed |
| **3** | **Risk register ranked by attacker gain, with treatment decisions** | **4 days** | **Completed (Ready for Review)** |
| 4 | Evidence pack: sample logs, request/response captures and findings register | 5 days | Planned |
| 5 | Policy set and developer action backlog the four-person team can work through | 5 days | Planned |
| 6 | Board summary, handover site and demo recording | 4 days | Planned |
