# Microfinance Lending Platform Security Assessment — GRC Audit Readiness Package

**Standard Alignment:** ISO/IEC 27001:2022 & NIST CSF 2.0  
**Client / Case Study:** Ezitech (Industry Case Study CS-501 — Fictional Microfinance Lender)  
**Assessor (Intern):** Md Ashikur Rahman  
**Document Date:** 26 December 2026  
**Assessment Window:** 13 December 2026 – 07 January 2027 *(25 days)*  
**Current Milestone:** Task 5 — Policy Set & Developer Action Backlog

---

## Executive Overview

This repository houses the Governance, Risk, and Compliance (GRC) audit readiness package for a **fictional microfinance lender** serving 40,000 borrowers via a web platform and Android mobile application. Following a competitor breach, the board requested a first-ever security assessment structured so a four-person engineering team can remediate findings while continuing to ship features.

Core governance documents completed so far:

- **[`docs/01-scope-and-authorisation.md`](docs/01-scope-and-authorisation.md)** — Dated Scope & Authorisation Statement, Rules of Engagement, ISO/IEC 27001:2022 control alignment, Lab-Only confirmation, and pre-testing sign-off block.
- **[`docs/02-test-plan.md`](docs/02-test-plan.md)** — Structured Test Plan mapping all six core modules to planned tests, expected evidence, lab environments, and ISO/IEC 27001:2022 Annex A controls.
- **[`docs/03-decision-log.md`](docs/03-decision-log.md)** — Governance Decision Log (`DL-001` staging-only testing vs. production; `DL-002` attacker-gain ranking & formal risk acceptances).
- **[`docs/04-control-mapping-matrix.md`](docs/04-control-mapping-matrix.md)** — ISO/IEC 27001:2022 Annex A & NIST CSF 2.0 Control Mapping Matrix (`CM-01`–`CM-18`).
- **[`docs/05-risk-register.md`](docs/05-risk-register.md)** *(+ [`05-risk-register.csv`](docs/05-risk-register.csv))* — Attacker-Gain Risk Register (`R-01`–`R-18`) with two formally accepted risks (`R-17`, `R-18`) and review dates.
- **[`docs/06-findings-register.md`](docs/06-findings-register.md)** *(+ [`06-findings-register.csv`](docs/06-findings-register.csv))* — Evidence-backed Findings Register (`F-01`–`F-03`) linking synthetic lab HTTP captures and proving log excerpts under `evidence/` back to controls and risks.
- **[`policies/`](policies/)** — Five short, one-page plain-language policies sized for a four-developer team: Access Control, Secrets Management, Logging & Monitoring, Secure SDLC, and Incident Response.
- **[`docs/07-developer-backlog.md`](docs/07-developer-backlog.md)** *(+ [`07-developer-backlog.csv`](docs/07-developer-backlog.csv))* — 16 prioritized developer tickets (`SEC-01`–`SEC-16`) capped at **9.5 dev-days This Sprint** (~24% of a 40 dev-day sprint) with the remaining 11 queued for **Next Quarter**.

---

## How Developers Pick Up a Ticket & How the Policy Set Is Maintained

### Picking Up a Security Ticket (While Still Shipping)
1. **Pull from `This Sprint` first:** In [`docs/07-developer-backlog.md`](docs/07-developer-backlog.md), pick the highest-priority `SEC-XX` ticket assigned to your role (`SEC-01`–`SEC-05` this sprint; `SEC-06`–`SEC-16` next quarter).
2. **Branch & reference the IDs:** Create a normal feature/fix branch and put `SEC-XX / CM-XX / R-XX` in your PR title (e.g., `fix(auth): SEC-02 / CM-07 parameterize login SQL`).
3. **Verify against acceptance criteria & test plan:** Complete every acceptance criterion in the ticket, run the linked `TP-XX` check on staging/local lab (synthetic data only), and pass the 3-point PR check from [`policies/04-secure-sdlc-policy.md`](policies/04-secure-sdlc-policy.md).
4. **Update evidence & flip status:** Save/attach the redacted verification output under `evidence/<module-id>/` and mark the control/ticket closed once merged after 1 peer review.

### Maintaining the 5-Policy Set (`policies/`)
- **One page or less, plain language:** Each file in `policies/` stays short enough to read in two minutes during onboarding or a PR review.
- **Named owner & review cadence:** Every policy names an owner (`Tech Lead`, `Backend Lead`, or `DevOps Lead`) and is reviewed **every 6 months**—or immediately after a security incident, new payment provider, or team role change.
- **Changes via pull request:** Propose updates through a normal PR reviewed by the Tech Lead. Any temporary exception (such as `R-17` or `R-18`) must be logged in [`docs/03-decision-log.md`](docs/03-decision-log.md) with a written justification and mandatory review date.

---

## How to Reproduce Each Finding on Your Own Lab

> **Own-Lab & Sample-Data Rule:** Only run these steps against your own local **OWASP Juice Shop** (`http://127.0.0.1:3000`) or free **PortSwigger Web Security Academy** labs using synthetic accounts. All captures in `evidence/` are synthetic sample artifacts generated in that format.

1. **`F-01` (`CM-01` / `R-09` → `SEC-09`):** Send 6 rapid failed logins to `POST /rest/user/login` with `WrongPass1`–`WrongPass6` for `borrower_a@lab.local`; confirm all return `HTTP 401` with no `429`/lockout. Compare with `evidence/MOD-01/`.
2. **`F-02` (`CM-04` / `R-04` → `SEC-04`):** Replay synthetic `borrower_a`'s token against `borrower_b`'s record ID and confirm `HTTP 200 OK` instead of `403`/`404`. Compare with `evidence/MOD-02/`.
3. **`F-03` (`CM-07` / `R-02` → `SEC-02`):** Send `{"email":"'","password":"x"}` to observe `SQLITE_ERROR`, then `{"email":"admin@lab.local'--","password":"invalid_password"}` to observe the auth-bypass `HTTP 200` token. Compare with `evidence/MOD-03/`.

Exact `curl` and `grep`/`awk` commands live in **[`docs/06-findings-register.md`](docs/06-findings-register.md)**.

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
| Five one-page small-team security policies | ISO 27001 Annex A.5.1, A.5.15, A.8.15, A.8.28, A.5.24 | `policies/01–05-*.md` |
| Prioritized 4-developer action backlog | ISO 27001 Clause 6.1.3; NIST CSF 2.0 `GV.RM`, `ID.IM` | `docs/07-developer-backlog.md`, `docs/07-developer-backlog.csv` |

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
│   ├── 06-findings-register.csv
│   ├── 07-developer-backlog.md
│   └── 07-developer-backlog.csv
├── evidence/
│   ├── MOD-01/
│   │   ├── TP-01_brute-force_http_capture.txt
│   │   └── TP-01_brute-force_auth_log.txt
│   ├── MOD-02/
│   │   ├── TP-03_idor-horizontal_http_capture.txt
│   │   └── TP-03_idor-horizontal_access_log.txt
│   ├── MOD-03/
│   │   ├── TP-05_sqli-login_http_capture.txt
│   │   └── TP-05_sqli-login_app_log.txt
│   └── MOD-05/
│       └── TP-08_combined-audit-log_excerpt.txt
└── policies/
    ├── 01-access-control-policy.md
    ├── 02-secrets-management-policy.md
    ├── 03-logging-and-monitoring-policy.md
    ├── 04-secure-sdlc-policy.md
    └── 05-incident-response-policy.md
```

---

## Roadmap (6-Task GRC Package)

| # | Task | Duration | Status |
| :---: | :--- | :---: | :--- |
| 1 | Scope, authorisation and test plan for the fictional lender's staging copy | 3 days | Completed |
| 2 | Control mapping matrix: ISO 27001 Annex A and NIST CSF to the six modules | 4 days | Completed |
| 3 | Risk register ranked by attacker gain, with treatment decisions | 4 days | Completed |
| 4 | Evidence pack: sample logs, request/response captures and findings register | 5 days | Completed |
| **5** | **Policy set and developer action backlog the four-person team can work through** | **5 days** | **Completed (Ready for Review)** |
| 6 | Board summary, handover site and demo recording | 4 days | Planned |
