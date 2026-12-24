# Microfinance Lending Platform Security Assessment — GRC Audit Readiness Package

**Standard Alignment:** ISO/IEC 27001:2022 & NIST CSF 2.0  
**Client / Case Study:** Ezitech (Industry Case Study CS-501 — Fictional Microfinance Lender)  
**Assessor (Intern):** Md Ashikur Rahman  
**Document Date:** 24 December 2026  
**Assessment Window:** 13 December 2026 – 07 January 2027 *(25 days)*  
**Current Milestone:** Task 2 — Control Mapping Matrix (ISO 27001 Annex A & NIST CSF 2.0)

---

## Executive Overview

This repository houses the Governance, Risk, and Compliance (GRC) audit readiness package for a **fictional microfinance lender** serving 40,000 borrowers via a web platform and Android mobile application. Following a competitor breach, the board requested a first-ever security assessment structured so a four-person engineering team can remediate findings while continuing to ship features.

Core governance documents completed so far:

- **[`docs/01-scope-and-authorisation.md`](docs/01-scope-and-authorisation.md)** — Dated Scope & Authorisation Statement, Rules of Engagement, ISO/IEC 27001:2022 control alignment, Lab-Only confirmation, and pre-testing sign-off block.
- **[`docs/02-test-plan.md`](docs/02-test-plan.md)** — Structured Test Plan mapping all six core modules to planned tests, expected evidence, lab environments, and ISO/IEC 27001:2022 Annex A controls.
- **[`docs/03-decision-log.md`](docs/03-decision-log.md)** — Architecture & Governance Decision Log (`DL-001`) documenting the staging-only vs. production testing trade-off and rationale.
- **[`docs/04-control-mapping-matrix.md`](docs/04-control-mapping-matrix.md)** — ISO/IEC 27001:2022 Annex A & NIST CSF 2.0 Control Mapping Matrix linking all six core modules to sensitive data touched, current-state ratings (`Present` / `Partial` / `Missing`), and named evidence artefacts.

---

## Dated Scope and Authorisation Statement *(Pre-Testing)*

**Effective Date:** 20 December 2026  
**Authorisation Status:** Authorised strictly for **isolated staging-copy / local lab simulation** only.

### In-Scope Modules (Six Core Modules)

All assessment activities are restricted to the following six core application modules:

1. **Authentication & Session Management (`MOD-01`):** Login flows, session token lifecycle, password reset, MFA handling, and logout invalidation.
2. **Authorisation & IDOR (`MOD-02`):** Role-based access control (RBAC), horizontal and vertical privilege boundaries, and object-level access on borrower/loan records.
3. **Injection (`MOD-03`):** Input validation and sanitisation against SQL injection, cross-site scripting (XSS), command injection, and template/API injection.
4. **Secrets & Git History (`MOD-04`):** Source code repositories, commit history, configuration files, environment templates, and build pipelines for exposed credentials or keys.
5. **Logging & Monitoring (`MOD-05`):** Security event logging, authentication/transaction audit trails, log integrity, and absence of sensitive PII/secrets in logs.
6. **Mobile API (`MOD-06`):** REST/JSON API endpoints consumed by the Android client, token handling, transport security, rate limiting, and API-level authorisation.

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

## How the Control Mapping Matrix Was Built & How Developers Use It

The matrix in **[`docs/04-control-mapping-matrix.md`](docs/04-control-mapping-matrix.md)** was built in three steps:

1. **Started from the data at risk:** For each of the six core modules (`MOD-01`–`MOD-06`), I listed the sensitive lending data it touches (**national ID numbers**, **bank details**, and **repayment history**).
2. **Selected only high-impact controls:** Instead of dumping every Annex A clause, I mapped **3 practical controls per module** (**18 total**) to specific **ISO/IEC 27001:2022 Annex A** IDs and **NIST CSF 2.0** function/category/subcategory references.
3. **Rated current state honestly and named evidence:** Because the lender has **four developers, no dedicated security specialist, and no prior assessment**, each row is rated **`Present` (1)**, **`Partial` (9)**, or **`Missing` (8)** and paired with the exact evidence artefact path under `evidence/<module-id>/` that will prove or refute it in Task 4.

### How the Four Developers Use It While Shipping

- **During feature PRs:** Check the `MOD-XX` rows for the module you are editing (e.g., adding a loan-lookup endpoint → review `CM-04`, `CM-05`, and `CM-18` for object-level ownership checks and minimal JSON fields).
- **For sprint prioritisation:** Pull `Missing` rows first—those are the gaps most likely to expose borrower IDs or bank details if exploited.
- **When closing a security ticket:** Attach or update the named evidence artefact for that `CM-XX` row (such as a redacted test capture or log excerpt) before flipping its status from `Missing`/`Partial` to `Present`.

---

## Key Governance References

| Requirement | Standard Reference | Repository Artifact |
| :--- | :--- | :--- |
| Pre-testing scope & rules of engagement | ISO 27001 Clause 4.3, Annex A.5.37, A.8.34 | `docs/01-scope-and-authorisation.md` |
| Environment separation & staging-only rule | ISO 27001 Annex A.8.31 | `docs/01-scope-and-authorisation.md`, `docs/03-decision-log.md` |
| Protection of PII & synthetic test data | ISO 27001 Annex A.5.34, A.8.33; NIST `PR.DS-01` | `docs/01-scope-and-authorisation.md`, `docs/03-decision-log.md` |
| Security testing plan & evidence targets | ISO 27001 Annex A.8.29, A.8.8; NIST `ID.RA-01` | `docs/02-test-plan.md` |
| Documented trade-off & risk rationale | ISO 27001 Clause 6.1.2, Clause 6.1.3 | `docs/03-decision-log.md` |
| Control mapping & evidence backbone | ISO 27001 Annex A; NIST CSF 2.0 (`PR`, `DE`, `ID`) | `docs/04-control-mapping-matrix.md` |

---

## Repository Structure

```text
.
├── README.md
└── docs/
    ├── 01-scope-and-authorisation.md
    ├── 02-test-plan.md
    ├── 03-decision-log.md
    └── 04-control-mapping-matrix.md
```

---

## Pre-Testing Sign-Off Summary

| Role | Name | Signature / Acknowledgement | Date |
| :--- | :--- | :--- | :--- |
| Tester | Md Ashikur Rahman | *Signed: Md Ashikur Rahman* | 20 December 2026 |

*(Full sign-off block and formal Rules of Engagement are recorded in [`docs/01-scope-and-authorisation.md`](docs/01-scope-and-authorisation.md).)*

---

## Roadmap (6-Task GRC Package)

| # | Task | Duration | Status |
| :---: | :--- | :---: | :--- |
| 1 | Scope, authorisation and test plan for the fictional lender's staging copy | 3 days | Completed |
| **2** | **Control mapping matrix: ISO 27001 Annex A and NIST CSF to the six modules** | **4 days** | **Completed (Ready for Review)** |
| 3 | Risk register ranked by attacker gain, with treatment decisions | 4 days | Planned |
| 4 | Evidence pack: sample logs, request/response captures and findings register | 5 days | Planned |
| 5 | Policy set and developer action backlog the four-person team can work through | 5 days | Planned |
| 6 | Board summary, handover site and demo recording | 4 days | Planned |
