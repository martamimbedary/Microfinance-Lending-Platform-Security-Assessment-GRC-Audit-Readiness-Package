# 04 — Control Mapping Matrix (ISO/IEC 27001:2022 & NIST CSF 2.0)

| Document Control | Value |
| --- | --- |
| **Document ID** | `GRC-CMM-001` |
| **Version** | `1.0` |
| **Standards Mapped** | ISO/IEC 27001:2022 (Annex A) & NIST CSF 2.0 (Functions / Categories / Subcategories) |
| **Client / Case Study** | Ezitech — Industry Case Study `CS-501` (Fictional Microfinance Lender) |
| **Prepared By** | Md Ashikur Rahman |
| **Date** | 24 December 2026 |
| **Parent Documents** | `01-scope-and-authorisation.md` (`GRC-AUTH-001`), `02-test-plan.md` (`GRC-TP-001`) |
| **Assumed Setup** | 4 developers, no dedicated security specialist, web platform + Android app, 40,000 borrowers, no prior security assessment |

---

## 1. Purpose & Design

This matrix links **ISO/IEC 27001:2022 Annex A** controls and **NIST CSF 2.0** references to the fictional microfinance lender's six core modules (`MOD-01`–`MOD-06`). It is deliberately kept to **18 high-impact controls**—the ones that actually protect **national ID numbers**, **bank details**, and **repayment history**—so any of the four developers can read and use it in under five minutes.

It acts as the **single backbone** connecting:

- **Task 3 (Risk Register):** every `Missing` or `Partial` row feeds directly into an attacker-gain risk entry.
- **Task 4 (Evidence Pack):** every row names the exact artefact path under `evidence/<module-id>/` that proves compliance or records a finding.
- **Task 5 (Policy Set & Developer Backlog):** remediation tickets reference `CM-XX` IDs so developers know which control a PR closes.

### Current-State Rating Legend

| Rating | Meaning for This Lender |
| --- | --- |
| **Present** | Baseline control is reasonably expected to exist by default in a modern web/Android stack (still subject to verification in Task 4). |
| **Partial** | Some mechanism exists, but enforcement, coverage, or documentation is incomplete or unverified for a 4-developer team with no security specialist. |
| **Missing** | No formal control, automation, review, or verification is in place for a platform that has never undergone a security assessment. |

---

## 2. Module-to-Sensitive-Data Scope

| Module ID | Module | Sensitive Lending Data Touched |
| --- | --- | --- |
| `MOD-01` | **Authentication & Session Management** | Login credentials, session cookies/JWTs, password-reset tokens (gates access to national ID numbers, bank details, and repayment history) |
| `MOD-02` | **Authorisation & IDOR** | Borrower national ID numbers, bank account numbers, loan agreements, repayment history |
| `MOD-03` | **Injection** | National ID numbers, bank details, repayment history, search/application inputs, backend database queries |
| `MOD-04` | **Secrets & Git History** | Database credentials, SMS/OTP and payment API keys, Android signing keys (indirect access to all 40,000 borrowers' records) |
| `MOD-05` | **Logging & Monitoring** | Audit trails of logins, loan approvals, and repayment updates (high risk if national IDs, bank details, or tokens leak into logs) |
| `MOD-06` | **Mobile API** | National ID numbers, bank details, repayment history, and bearer tokens transmitted between the Android app and backend |

---

## 3. Control Mapping Matrix

| ID | Module | Sensitive Data Touched | ISO/IEC 27001:2022 Annex A | NIST CSF 2.0 Reference | Current State | Named Evidence Artefact | Why It Matters |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `CM-01` | **Auth & Session (**`MOD-01`**)** | Credentials, session tokens | `A.8.5` Secure authentication | `PR.AA-03` (Protect / Identity & Access) | **Partial** | `evidence/MOD-01/TP-01_auth-cookie-throttle_capture.md` | Stops credential stuffing and weak logins from exposing borrower accounts. |
| `CM-02` | **Auth & Session (**`MOD-01`**)** | Passwords, reset tokens | `A.5.17` Authentication information | `PR.AA-01` (Protect / Identity & Access) | **Partial** | `evidence/MOD-01/TP-02_password-reset-flow_capture.md` | Ensures reset tokens are single-use, expire fast, and logout kills active sessions. |
| `CM-03` | **Auth & Session (**`MOD-01`**)** | Session cookies, JWTs | `A.8.24` Use of cryptography | `PR.DS-02` (Protect / Data Security) | **Partial** | `evidence/MOD-01/TP-01_session-flags-jwt_headers.txt` | Verifies `HttpOnly`, `Secure`, `SameSite`, and strong JWT signing protect sessions. |
| `CM-04` | **Authorisation & IDOR (**`MOD-02`**)** | National IDs, bank details, repayment history | `A.5.15` Access control | `PR.AA-05` (Protect / Identity & Access) | **Missing** | `evidence/MOD-02/TP-03_idor-horizontal-compare_capture.md` | Prevents borrower A from changing an ID parameter to view borrower B's loan or ID. |
| `CM-05` | **Authorisation & IDOR (**`MOD-02`**)** | Loan records, repayment status | `A.8.3` Information access restriction | `PR.AA-05` (Protect / Identity & Access) | **Partial** | `evidence/MOD-02/TP-04_rbac-vertical-denial_capture.md` | Confirms backend endpoints enforce roles rather than hiding buttons in the UI. |
| `CM-06` | **Authorisation & IDOR (**`MOD-02`**)** | Admin loan approvals, borrower PII | `A.8.2` Privileged access rights | `PR.AA-05` (Protect / Identity & Access) | **Missing** | `evidence/MOD-02/privileged-access-review-checklist.md` | Keeps loan-approval and admin privileges limited to authorized staff accounts. |
| `CM-07` | **Injection (**`MOD-03`**)** | National IDs, bank details, repayment history | `A.8.28` Secure coding | `PR.PS-06` (Protect / Platform Security) | **Partial** | `evidence/MOD-03/TP-05_sqli-param-check_capture.md` | Stops SQL injection from dumping the borrower database or bypassing login. |
| `CM-08` | **Injection (**`MOD-03`**)** | Web forms, borrower profile views | `A.8.26` Application security requirements | `PR.PS-06` (Protect / Platform Security) | **Missing** | `evidence/MOD-03/TP-06_xss-encoding-csp_capture.md` | Gives developers clear input-validation and CSP rules so XSS cannot steal sessions. |
| `CM-09` | **Injection (**`MOD-03`**)** | All user-supplied web inputs | `A.8.29` Security testing in development and acceptance | `ID.RA-01` (Identify / Risk Assessment) | **Missing** | `evidence/MOD-03/staging-injection-test-summary.md` | Replaces ad-hoc releases with repeatable staging checks before code ships. |
| `CM-10` | **Secrets & Git (**`MOD-04`**)** | Source code, repo config | `A.8.4` Access to source code | `PR.AA-05` (Protect / Identity & Access) | **Partial** | `evidence/MOD-04/repo-access-branch-protection.png` | Limits who can push directly to main or read environment configuration. |
| `CM-11` | **Secrets & Git (**`MOD-04`**)** | DB creds, API & signing keys | `A.8.12` Data leakage prevention | `PR.DS-01` (Protect / Data Security) | **Missing** | `evidence/MOD-04/TP-07_secret-scan-excerpt_redacted.txt` | Catches leaked `.env` files and hardcoded keys before they hit Git history. |
| `CM-12` | **Secrets & Git (**`MOD-04`**)** | Staging vs. prod secrets/configs | `A.8.9` Configuration management | `PR.PS-01` (Protect / Platform Security) | **Partial** | `evidence/MOD-04/TP-07_gitignore-env-parity.md` | Keeps staging and production keys separate so a lab leak never touches live funds. |
| `CM-13` | **Logging (**`MOD-05`**)** | Login, `403`, loan-change audit trails | `A.8.15` Logging | `PR.PS-04` (Protect / Platform Security) | **Partial** | `evidence/MOD-05/TP-08_audit-log-sample_excerpt.json` | Records who changed a loan or failed login so incidents can be traced. |
| `CM-14` | **Logging (**`MOD-05`**)** | Security events & anomalies | `A.8.16` Monitoring activities | `DE.CM-09` (Detect / Continuous Monitoring) | **Missing** | `evidence/MOD-05/alert-thresholds-runbook.md` | Alerts a small team to repeated login failures or spikes in `403` errors without a SOC. |
| `CM-15` | **Logging (**`MOD-05`**)** | National IDs, bank details, tokens | `A.5.34` Privacy and protection of PII | `PR.DS-01` (Protect / Data Security) | **Missing** | `evidence/MOD-05/TP-08_log-pii-redaction-check.txt` | Ensures borrowers' ID numbers, bank details, and JWTs never appear in plain logs. |
| `CM-16` | **Mobile API (**`MOD-06`**)** | API endpoints, borrower profiles | `A.8.20` Networks security | `PR.IR-01` (Protect / Resilience) | **Partial** | `evidence/MOD-06/TP-09_api-rate-limit-check.md` | Protects repayment and lookup APIs from automated scraping and brute force. |
| `CM-17` | **Mobile API (**`MOD-06`**)** | Credentials, IDs, bank details in transit | `A.8.24` Use of cryptography | `PR.DS-02` (Protect / Data Security) | **Present** | `evidence/MOD-06/TP-09_tls-headers-check.txt` | Baseline HTTPS/TLS encrypts borrower data between Android client and backend. |
| `CM-18` | **Mobile API (**`MOD-06`**)** | JSON responses (IDs, bank details, history) | `A.8.3` Information access restriction | `PR.AA-05` (Protect / Identity & Access) | **Missing** | `evidence/MOD-06/TP-09_bola-field-minimization.json` | Prevents API responses from returning extra borrower fields the screen never uses. |

---

## 4. Current-State Summary (Snapshot for Risk Register)

| Module ID | Module | Present | Partial | Missing | Total Controls |
| --- | --- | --- | --- | --- | --- |
| `MOD-01` | Authentication & Session Management | 0 | 3 | 0 | 3 |
| `MOD-02` | Authorisation & IDOR | 0 | 1 | 2 | 3 |
| `MOD-03` | Injection | 0 | 1 | 2 | 3 |
| `MOD-04` | Secrets & Git History | 0 | 2 | 1 | 3 |
| `MOD-05` | Logging & Monitoring | 0 | 1 | 2 | 3 |
| `MOD-06` | Mobile API | 1 | 1 | 1 | 3 |
| **Total** | **All Six Core Modules** | **1** | **9** | **8** | **18** |

**Key takeaway for Task 3:** Almost half of the core controls (**8 of 18**) are `Missing`, concentrated in **Authorisation/IDOR (**`MOD-02`**)**, **Injection (**`MOD-03`**)**, and **Logging (**`MOD-05`**)**. Those gaps represent the highest attacker gain on a microfinance platform holding national IDs, bank details, and repayment history.

---

*Document History:* `v1.0` *— 24 December 2026 — Initial ISO/IEC 27001:2022 & NIST CSF 2.0 control mapping matrix prepared by Md Ashikur Rahman.*
