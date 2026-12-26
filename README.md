# Microfinance Lending Platform Security Assessment — GRC Audit Readiness Package

**Standard Alignment:** ISO/IEC 27001:2022 & NIST CSF 2.0  
**Client / Case Study:** Ezitech (Industry Case Study CS-501 — Fictional Microfinance Lender)  
**Assessor (Intern):** Md Ashikur Rahman  
**Document Date:** 26 December 2026  
**Assessment Window:** 13 December 2026 – 07 January 2027 *(25 days)*  
**Current Milestone:** Task 4 — Evidence Pack & Findings Register

---

## Executive Overview

This repository houses the Governance, Risk, and Compliance (GRC) audit readiness package for a **fictional microfinance lender** serving 40,000 borrowers via a web platform and Android mobile application. Following a competitor breach, the board requested a first-ever security assessment structured so a four-person engineering team can remediate findings while continuing to ship features.

Core governance documents completed so far:

- **[`docs/01-scope-and-authorisation.md`](docs/01-scope-and-authorisation.md)** — Dated Scope & Authorisation Statement, Rules of Engagement, ISO/IEC 27001:2022 control alignment, Lab-Only confirmation, and pre-testing sign-off block.
- **[`docs/02-test-plan.md`](docs/02-test-plan.md)** — Structured Test Plan mapping all six core modules to planned tests, expected evidence, lab environments, and ISO/IEC 27001:2022 Annex A controls.
- **[`docs/03-decision-log.md`](docs/03-decision-log.md)** — Architecture & Governance Decision Log (`DL-001` staging-only testing vs. production; `DL-002` attacker-gain ranking & formal risk acceptances).
- **[`docs/04-control-mapping-matrix.md`](docs/04-control-mapping-matrix.md)** — ISO/IEC 27001:2022 Annex A & NIST CSF 2.0 Control Mapping Matrix linking all six core modules to sensitive data touched, current-state ratings (`Present` / `Partial` / `Missing`), and named evidence artefacts.
- **[`docs/05-risk-register.md`](docs/05-risk-register.md)** *(+ [`05-risk-register.csv`](docs/05-risk-register.csv))* — Attacker-Gain Risk Register (`R-01`–`R-18`) turning every `Missing`/`Partial` control gap plus the `DL-001` residual risk into a ranked treatment plan with two formally accepted risks and review dates.
- **[`docs/06-findings-register.md`](docs/06-findings-register.md)** *(+ [`06-findings-register.csv`](docs/06-findings-register.csv))* — Evidence-backed Findings Register (`F-01`–`F-03`) linking synthetic lab HTTP captures and proving log excerpts under `evidence/` directly back to controls (`CM-XX`) and risks (`R-XX`).

---

## How to Reproduce Each Finding on Your Own Lab

> **Own-Lab & Sample-Data Rule:** Only run these steps against your own local **OWASP Juice Shop** (`http://127.0.0.1:3000`) or free **PortSwigger Web Security Academy** labs using synthetic accounts (`borrower_a@lab.local`, `borrower_b@lab.local`, `admin@lab.local`). All captures committed in `evidence/` are synthetic sample artifacts generated in that format.

### Prerequisites
- Docker (or local Node.js install) to start OWASP Juice Shop: `docker run --rm -p 3000:3000 bkimminich/juice-shop`
- `curl`, `grep`/`awk`, and (optional) Burp Suite Community Edition to inspect HTTP traffic.

### Quick Reproduction Steps
1. **`F-01` (Brute-Force Pattern → `CM-01` / `R-09`):** Send 6 rapid failed logins to `POST /rest/user/login` with `WrongPass1`–`WrongPass6` for `borrower_a@lab.local`. Confirm all return `HTTP 401` with no `HTTP 429` or lockout header. Compare with [`evidence/MOD-01/TP-01_brute-force_http_capture.txt`](evidence/MOD-01/TP-01_brute-force_http_capture.txt) and [`TP-01_brute-force_auth_log.txt`](evidence/MOD-01/TP-01_brute-force_auth_log.txt).
2. **`F-02` (Horizontal IDOR → `CM-04` / `R-04`):** Log in as synthetic `borrower_a` and `borrower_b` (or use PortSwigger's Access Control IDOR lab / Juice Shop `/rest/basket/{id}`). Replay `borrower_a`'s bearer token against `borrower_b`'s record ID and confirm the server returns `HTTP 200 OK` instead of `403`/`404`. Compare with [`evidence/MOD-02/TP-03_idor-horizontal_http_capture.txt`](evidence/MOD-02/TP-03_idor-horizontal_http_capture.txt) and [`TP-03_idor-horizontal_access_log.txt`](evidence/MOD-02/TP-03_idor-horizontal_access_log.txt).
3. **`F-03` (SQL Injection Auth Bypass → `CM-07` / `R-02`):** Send `{"email":"'","password":"x"}` to `POST /rest/user/login` to observe the verbose `SQLITE_ERROR` (`HTTP 500`), then send `{"email":"admin@lab.local'--","password":"invalid_password"}` to observe the auth-bypass `HTTP 200` token. Compare with [`evidence/MOD-03/TP-05_sqli-login_http_capture.txt`](evidence/MOD-03/TP-05_sqli-login_http_capture.txt) and [`TP-05_sqli-login_app_log.txt`](evidence/MOD-03/TP-05_sqli-login_app_log.txt).

Exact `curl` commands and `grep`/`awk` log-verification one-liners are documented in **[`docs/06-findings-register.md`](docs/06-findings-register.md)**.

---

## How Attacker-Gain Ranking Works & How a Developer Reads the Risk Register

The risk register in **[`docs/05-risk-register.md`](docs/05-risk-register.md)** (and [`05-risk-register.csv`](docs/05-risk-register.csv)) pulls all **17** `Missing` (`8`) and `Partial` (`9`) controls from `docs/04-control-mapping-matrix.md` plus the **1** staging-only residual risk from `DL-001` (**18 risks total**), sorted strictly by **real-world attacker gain** instead of generic CVSS scanner scores:

1. **Tier 1 — Full Platform & Fraud Control (`R-01`–`R-03`):** Leaked DB/payment keys, SQL injection, and missing privileged-access checks.
2. **Tier 2 — Bulk Borrower Data Extraction (`R-04`–`R-08`):** Horizontal IDOR, Mobile API BOLA, missing backend RBAC, unredacted PII in logs, and staging-to-prod secret overlap.
3. **Tier 3 — Account Takeover & Scraping Enablers (`R-09`–`R-13`):** Weak logins, reset/logout flaws, cookie/JWT issues, missing XSS/CSP, and unthrottled APIs.
4. **Tier 4 — Blindness, Drift & Regression Risk (`R-14`–`R-18`):** Branch protection gaps, missing alerts/logs, deferred CI scanning (`R-17`, accepted until **07 Apr 2027**), and staging-only drift (`R-18`, accepted until **31 Mar 2027**).

**For developers:** Start at the lowest-numbered `Mitigate` row (`R-01` → `R-16`) assigned to your role, read `Asset at Stake` + `Attacker Path`, and use the linked `CM-XX` / `F-XX` capture to verify your fix before closing the ticket.

---

## Key Governance References

| Requirement | Standard Reference | Repository Artifact |
| :--- | :--- | :--- |
| Pre-testing scope & rules of engagement | ISO 27001 Clause 4.3, Annex A.5.37, A.8.34 | `docs/01-scope-and-authorisation.md` |
| Environment separation & staging-only rule | ISO 27001 Annex A.8.31 | `docs/01-scope-and-authorisation.md`, `docs/03-decision-log.md` |
| Protection of PII & synthetic test data | ISO 27001 Annex A.5.34, A.8.33; NIST `PR.DS-01` | `docs/01-scope-and-authorisation.md`, `docs/03-decision-log.md` |
| Security testing plan & evidence targets | ISO 27001 Annex A.8.29, A.8.8; NIST `ID.RA-01` | `docs/02-test-plan.md` |
| Documented trade-offs & risk rationale | ISO 27001 Clause 6.1.2, Clause 6.1.3 | `docs/03-decision-log.md` (`DL-001`, `DL-002`) |
| Control mapping & evidence backbone | ISO 27001 Annex A; NIST CSF 2.0 (`PR`, `DE`, `ID`) | `docs/04-control-mapping-matrix.md` |
| Attacker-gain risk register & acceptances | ISO 27001 Clauses 6.1.2–6.1.3; NIST CSF 2.0 `ID.RA`, `GV.RM` | `docs/05-risk-register.md`, `docs/05-risk-register.csv` |
| Findings register & lab evidence captures | ISO 27001 Annex A.8.29, A.8.15, A.5.33; NIST `ID.RA-01` | `docs/06-findings-register.md`, `evidence/` |

---

## Repository Structure

```text
.
├── README.md
├── docs/
│   ├── 01-scope-and-authorisation.md
│   ├── 02-test-plan.md
│   ├── 03-decision-log.md
│   ├── 04-control-mapping-matrix.md
│   ├── 05-risk-register.md
│   ├── 05-risk-register.csv
│   ├── 06-findings-register.md
│   └── 06-findings-register.csv
└── evidence/
    ├── MOD-01/
    │   ├── TP-01_brute-force_http_capture.txt
    │   └── TP-01_brute-force_auth_log.txt
    ├── MOD-02/
    │   ├── TP-03_idor-horizontal_http_capture.txt
    │   └── TP-03_idor-horizontal_access_log.txt
    ├── MOD-03/
    │   ├── TP-05_sqli-login_http_capture.txt
    │   └── TP-05_sqli-login_app_log.txt
    └── MOD-05/
        └── TP-08_combined-audit-log_excerpt.txt
```

---

## Roadmap (6-Task GRC Package)

| # | Task | Duration | Status |
| :---: | :--- | :---: | :--- |
| 1 | Scope, authorisation and test plan for the fictional lender's staging copy | 3 days | Completed |
| 2 | Control mapping matrix: ISO 27001 Annex A and NIST CSF to the six modules | 4 days | Completed |
| 3 | Risk register ranked by attacker gain, with treatment decisions | 4 days | Completed |
| **4** | **Evidence pack: sample logs, request/response captures and findings register** | **5 days** | **Completed (Ready for Review)** |
| 5 | Policy set and developer action backlog the four-person team can work through | 5 days | Planned |
| 6 | Board summary, handover site and demo recording | 4 days | Planned |
