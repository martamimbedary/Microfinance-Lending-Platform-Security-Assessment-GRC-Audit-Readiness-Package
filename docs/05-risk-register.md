# 05 — Risk Register Ranked by Attacker Gain

| Document Control | Value |
| --- | --- |
| **Document ID** | `GRC-RR-001` |
| **Version** | `1.0` |
| **Standard Alignment** | ISO/IEC 27001:2022 (Clauses 6.1.2, 6.1.3) & NIST CSF 2.0 (`ID.RA-01`–`ID.RA-08`, `GV.RM-01`–`GV.RM-03`) |
| **Client / Case Study** | Ezitech — Industry Case Study `CS-501` (Fictional Microfinance Lender) |
| **Prepared By** | Md Ashikur Rahman |
| **Date** | 25 December 2026 |
| **Parent Documents** | `04-control-mapping-matrix.md` (`GRC-CMM-001`), `03-decision-log.md` (`DL-001`, `DL-002`) |
| **Companion Export** | `05-risk-register.csv` |
| **Scope Basis** | All **17** `Missing` (`8`) and `Partial` (`9`) controls from `GRC-CMM-001`, plus **1** residual scope risk from `DL-001` (**18** risks total). `CM-17` (`Present` — TLS/HTTPS) is excluded as a gap pending verification in Task 4. |

---

## 1. Ranking Method: Attacker Gain Over Scanner Severity

Automated vulnerability scanners rank issues by generic CVSS/severity scores without knowing what business data sits behind an endpoint. On a microfinance platform holding **40,000 borrowers' national ID numbers, bank account details, and repayment histories**, a "Medium" missing ownership check (`IDOR`) lets an attacker steal every borrower's financial record—far more damaging than a "High" scanner alert on an internal banner or library version.

In line with **NIST CSF 2.0 (**`ID.RA` **/** `GV.RM`**)** and **ISO/IEC 27001:2022 Clause 6.1.2**, every risk in this register is sorted from **Rank 1 (highest attacker gain)** to **Rank 18 (lowest direct attacker gain)** across four business-gain tiers:

| Tier | Rank Range | Attacker-Gain Definition | Example on This Platform |
| --- | --- | --- | --- |
| **Tier 1 — Full Platform & Fraud Control** | `1–3` | Direct control of live funds, entire database, signing keys, or admin loan approvals across all **40,000 borrowers**. | Leaked DB/payment keys (`R-01`), SQLi dump (`R-02`), admin privilege gap (`R-03`). |
| **Tier 2 — Bulk Borrower Data Extraction** | `4–8` | Automated or repeatable theft of hundreds to 40,000 borrowers' **national IDs, bank details, and repayment histories** without full admin control. | Horizontal IDOR (`R-04`), Mobile API BOLA (`R-05`), unredacted PII in logs (`R-07`). |
| **Tier 3 — Account Takeover & Scraping Enablers** | `9–13` | Compromise of individual or small groups of borrower accounts, session theft, or accelerated scraping of exposed endpoints. | Credential stuffing (`R-09`), weak reset/logout (`R-10`), missing XSS/CSP (`R-12`). |
| **Tier 4 — Blindness, Drift & Regression Risk** | `14–18` | Does not hand an attacker data by itself, but extends dwell time, weakens forensics, or allows fixed flaws to return. | No alerting (`R-15`), incomplete audit logs (`R-16`), staging-only drift (`R-18`). |

### Likelihood & Impact Scale

- **Likelihood** *(untested platform, 4 developers, no dedicated security engineer)*:
  - **High:** Trivially discoverable/exploitable with basic tools or predictable IDs and no compensating control in place.
  - **Medium:** Requires moderate effort, valid low-privilege account, phishing/intercept, or specific precondition.
  - **Low:** Requires insider access, rare timing, or chained failures across multiple components.
- **Impact** *(microfinance borrower harm, regulatory exposure, and operational disruption)*:
  - **Critical:** Mass exposure/alteration of **40,000 borrowers' national IDs, bank details, or loan funds**; existential trust loss.
  - **High:** Significant subset of borrower PII/financial records exposed, fraudulent loan approvals, or severe audit finding.
  - **Medium:** Single-to-small-group account takeover, delayed breach detection, or moderate rework.
  - **Low:** Minor visibility gap or bounded residual risk covered by compensating controls.

### Treatment Decision Key (`ISO 27001 Clause 6.1.3` & `NIST CSF 2.0`)

- **Mitigate:** Reduce likelihood or attacker gain with concrete engineering controls scheduled into the 4-developer backlog.
- **Accept:** Formally accept the residual risk for a defined period with written justification, compensating controls, and a mandatory review date. *(A 4-developer team cannot fix everything on day one.)*
- **Transfer:** Not applied as primary control for technical coding flaws here; cyber-liability insurance is noted separately as a board-level option for Task 6.
- **Avoid:** Discontinuing the web/Android lending platform is not viable because digital lending is the core business model.

---

## 2. Attacker-Gain Risk Register *(Sorted Rank 1 → 18)*

| Rank | Risk ID | Source (`CM` / `DL`) | Module | Asset at Stake | Attacker Path | Attacker Gain & Ranking Rationale | Likelihood | Impact | Treatment | Treatment Reasoning | Owner Role | Target / Review Date |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **1** | `R-01` | `CM-11` *(Missing)* | `MOD-04` Secrets & Git | DB credentials, SMS/OTP & payment API keys, Android signing key (all 40,000 borrowers' records & funds) | Attacker accesses a leaked repo, backup, or developer token and mines Git history/`.env` commits for hardcoded credentials and keys. | **Full platform takeover & direct fraud.** Unlike a single-app bug, live DB/payment keys yield instant access to all 40,000 borrowers' national IDs, bank details, OTP bypass, and rogue APK signing. | High | Critical | **Mitigate** | Rotate any suspected keys, purge history secrets, enforce pre-commit/CI secret scanning, and move secrets to a vault/env manager. | Backend / DevOps Lead | `15 Jan 2027` |
| **2** | `R-02` | `CM-07` *(Partial)* | `MOD-03` Injection | National IDs, bank account numbers, repayment history, user credentials | Unauthenticated or logged-in attacker submits crafted SQL payloads in login, search, or loan-application inputs backed by string-concatenated queries. | **Bulk database dump or instant auth bypass.** A single exploitable query exfiltrates the entire 40,000-borrower database or bypasses login into an admin session. | Medium | Critical | **Mitigate** | Replace all dynamic SQL with parameterized queries/ORM bindings across login, search, and loan forms; verify with `TP-05`. | Backend Lead | `15 Jan 2027` |
| **3** | `R-03` | `CM-06` *(Missing)* | `MOD-02` Auth & IDOR | Admin loan-approval workflows, disbursement controls, all borrower PII | Attacker compromises a staff account or discovers an unprotected admin route lacking MFA/least-privilege checks and approves unauthorized loans or exports borrower lists. | **Direct financial disbursement fraud & mass export.** Admin privilege control directly guards money leaving the platform and bulk PII export capabilities. | Medium | Critical | **Mitigate** | Enforce least-privilege RBAC for admin/loan-officer roles, require MFA on privileged accounts, and run quarterly privileged-access reviews. | Tech Lead / Ops Manager | `22 Jan 2027` |
| **4** | `R-04` | `CM-04` *(Missing)* | `MOD-02` Auth & IDOR | Other borrowers' national IDs, bank details, loan agreements, repayment history | Authenticated `borrower_a` changes a numeric/predictable `loan_id` or `user_id` parameter in a web/API URL to request `borrower_b`'s record. | **Mass horizontal PII & bank-detail theft.** Ranked above UI/session bugs because any borrower account can iterate IDs to harvest all 40,000 profiles silently with no admin login needed. | High | Critical | **Mitigate** | Add server-side ownership checks (`record.owner_id == session.user_id`) on every borrower/loan endpoint and use non-sequential UUIDs; verify with `TP-03`. | Backend Dev A | `22 Jan 2027` |
| **5** | `R-05` | `CM-18` *(Missing)* | `MOD-06` Mobile API | JSON payloads containing national IDs, bank details, and repayment history | Attacker intercepts their own Android API traffic, swaps object IDs (BOLA), and collects extra sensitive fields returned by verbose API serializers even when the mobile UI hides them. | **Silent bulk PII extraction via mobile backend.** Mobile APIs rarely enforce screen-level minimization, so a single endpoint leak exposes far more borrower data than the UI shows. | High | High | **Mitigate** | Apply object-level ownership checks on all Android REST endpoints and switch to explicit DTO allow-lists so responses return only UI-required fields; verify with `TP-09`. | Mobile / API Dev | `29 Jan 2027` |
| **6** | `R-06` | `CM-05` *(Partial)* | `MOD-02` Auth & IDOR | Restricted loan records, repayment statuses, staff-only update endpoints | Low-privileged borrower inspects frontend JS or network calls, finds hidden staff routes, and invokes them directly because the UI hides buttons instead of enforcing roles server-side. | **Vertical privilege escalation to staff actions.** Lets an ordinary borrower alter repayment status or view restricted loan records without stealing a staff password. | Medium | High | **Mitigate** | Move all role checks into backend middleware with deny-by-default authorization on non-public routes; verify with `TP-04`. | Backend Dev A | `29 Jan 2027` |
| **7** | `R-07` | `CM-15` *(Missing)* | `MOD-05` Logging & Monitoring | Plaintext national IDs, bank details, passwords, and active JWTs written to logs | Attacker (or unauthorized internal reader) accesses log files, crash dumps, or monitoring exports where request bodies, auth headers, or borrower payloads were logged unredacted. | **Secondary plaintext PII & live-token theft.** Even if the main DB is protected, leaking active JWTs and raw IDs into logs creates a quiet backdoor to borrower accounts and data. | Medium | High | **Mitigate** | Implement a central log-redaction filter stripping `Authorization` headers, passwords, national IDs, and bank account numbers before persistence; verify with `TP-08`. | Backend Dev B | `05 Feb 2027` |
| **8** | `R-08` | `CM-12` *(Partial)* | `MOD-04` Secrets & Git | Production vs. staging API keys, DB connection strings, environment configs | A shared credential or misconfigured `.env` file allows a compromise or accidental exposure of the lower-security staging copy to pivot directly into production databases or payment gateways. | **Staging-to-production blast radius.** Turns a low-cost lab/staging mistake into a full 40,000-borrower live breach. | Medium | Critical | **Mitigate** | Strictly separate staging and production credentials, enforce `.gitignore` rules for `.env` files, and maintain a staging-vs-prod config parity checklist (`DL-001`). | DevOps / Backend Lead | `05 Feb 2027` |
| **9** | `R-09` | `CM-01` *(Partial)* | `MOD-01` Auth & Session | Borrower login credentials, profile access (IDs, bank details, repayment history) | Attacker replays leaked password lists (credential stuffing) or brute-forces weak borrower passwords against login endpoints lacking throttling or lockout. | **Targeted-to-bulk individual account takeover.** Automated guessing unlocks real accounts containing sensitive lending data, though typically slower than SQLi or IDOR. | High | High | **Mitigate** | Add per-IP/per-account rate limiting, progressive backoff/lockout, and strong password rules (plus optional MFA for staff first); verify with `TP-01`. | Backend Dev B | `12 Feb 2027` |
| **10** | `R-10` | `CM-02` *(Partial)* | `MOD-01` Auth & Session | Password-reset tokens, active session tokens, borrower accounts | Attacker abuses predictable/reusable reset links, enumerates valid borrower emails/phones, or replays a session token after logout on a shared device. | **Persistent single-account takeover.** Directly exposes one borrower's national ID, bank details, and repayment history; lower rank than IDOR because it scales per target. | Medium | High | **Mitigate** | Generate cryptographically random single-use reset tokens (15-min TTL), return generic reset messages, and revoke sessions server-side on logout; verify with `TP-02`. | Backend Dev B | `12 Feb 2027` |
| **11** | `R-11` | `CM-03` *(Partial)* | `MOD-01` Auth & Session | Session cookies, JWT signing keys & bearer tokens | Attacker intercepts tokens missing `Secure`/`HttpOnly`/`SameSite` flags, or exploits weak JWT algorithm/expiry validation to forge or replay an active session. | **Passwordless session hijack.** Grants full access as the victim borrower or staff member without triggering a login event, bounded to intercepted/targeted sessions. | Medium | High | **Mitigate** | Set `HttpOnly`, `Secure`, `SameSite=Lax/Strict` on cookies, enforce short-lived JWTs with explicit algorithm pinning, and rotate signing secrets; verify with `TP-01`. | Backend Dev B | `19 Feb 2027` |
| **12** | `R-12` | `CM-08` *(Missing)* | `MOD-03` Injection | Active browser sessions, displayed bank/repayment details on web forms | Attacker injects benign/malicious script into borrower profile, feedback, or search fields lacking HTML encoding and CSP; script executes when a borrower or loan officer views the page. | **Session theft & UI spoofing.** Gains control of the viewer's browser session (borrower or loan officer), but usually requires user interaction or view rather than direct DB access. | Medium | Medium | **Mitigate** | Enable context-aware output encoding in templates, sanitize rich inputs, and deploy a baseline Content Security Policy (`Content-Security-Policy`); verify with `TP-06`. | Frontend / Web Dev | `26 Feb 2027` |
| **13** | `R-13` | `CM-16` *(Partial)* | `MOD-06` Mobile API | Mobile REST endpoints, borrower lookup & repayment APIs | Attacker sends high-frequency automated requests to lookup or repayment endpoints lacking rate limits to enumerate IDs faster or abuse API resources. | **Force multiplier for scraping & abuse.** Does not leak data alone, but lets attackers drain data discovered via `R-04`/`R-05` in minutes instead of hours. | High | Medium | **Mitigate** | Apply gateway/app-level rate limits per IP and authenticated user (with `429 Too Many Requests` headers) on auth, lookup, and repayment endpoints; verify with `TP-09`. | Mobile / API Dev | `26 Feb 2027` |
| **14** | `R-14` | `CM-10` *(Partial)* | `MOD-04` Secrets & Git | Source code repository, `main` branch, CI/CD configs | Compromised developer account or accidental direct push modifies security middleware, auth checks, or payment logic without peer review. | **Code-level backdoor / bypass risk.** High potential impact if abused, but lower direct likelihood than public-facing vulnerabilities because it requires repo write access first. | Low | High | **Mitigate** | Enforce branch protection on `main`, require at least one peer PR review, enable 2FA on GitHub accounts, and remove unused collaborator access. | Tech Lead | `05 Mar 2027` |
| **15** | `R-15` | `CM-14` *(Missing)* | `MOD-05` Logging & Monitoring | Security telemetry (login failures, `403` bursts, unusual API traffic) | Attacker executes credential stuffing (`R-09`) or IDOR scraping (`R-04`) repeatedly; with zero alerts configured, the four-person team discovers the breach only after external reports. | **Extended stealth & dwell time.** Yields no data directly, but multiplies total borrower loss by preventing rapid containment. | High | Medium | **Mitigate** | Set lightweight threshold alerts (e.g., email/Slack on &gt;20 failed logins/5 min or `403` spikes) using built-in platform logs—no full SOC required. | Backend Lead | `12 Mar 2027` |
| **16** | `R-16` | `CM-13` *(Partial)* | `MOD-05` Logging & Monitoring | Audit trail of logins, `403` denials, loan approvals, repayment edits | Attacker modifies a loan record or probes admin endpoints; missing actor/timestamp/outcome fields prevent investigators from proving what changed or who did it. | **Forensic blindness & compliance failure.** Does not aid initial entry, but blocks incident reconstruction and audit defense under ISO 27001 `A.8.15`. | Medium | Medium | **Mitigate** | Standardize structured JSON audit logs capturing `timestamp`, `actor_id`, `action`, `resource_id`, `outcome`, and `source_ip` (no PII/secrets); verify with `TP-08`. | Backend Dev B | `12 Mar 2027` |
| **17** | `R-17` | `CM-09` *(Missing)* | `MOD-03` Injection | Future web/API code changes affecting user-supplied inputs | Developer ships a new search or loan-form endpoint without automated security/injection regression testing, accidentally re-introducing SQLi or XSS into staging/production. | **Regression window (future gain).** Yields zero immediate attacker gain on its own, but increases the chance that `R-02`/`R-12` return after initial fixes ship. | Medium | Medium | **Accept** *(90-Day Time-Bound)* | **Formally accepted temporarily.** See Section 3 for written justification, compensating manual PR/staging checks, and review date. | Tech Lead | **Review:** `07 Apr 2027` |
| **18** | `R-18` | `DL-001` *(Scope Residual)* | `ALL` *(Prod Config)* | Live cloud/WAF rules, production TLS edge config, live env var drift | Staging-only testing (`DL-001`) never executes against live production infrastructure, so a prod-only misconfiguration (e.g., disabled WAF rule or permissive CORS header) could go undetected until reviewed separately. | **Residual blind spot (prod-only drift).** Lowest direct rank because it does not assert an existing exploit—only unverified production parity after staging fixes. | Low | High | **Accept** *(Scope Trade-Off)* | **Formally accepted per** `DL-001`**.** Testing production during a first-ever assessment risks exposing 40,000 live borrowers. See Section 3 for written justification and compensating controls. | Board / Tech Lead | **Review:** `31 Mar 2027` |

---

## 3. Formally Accepted Risks — Written Justifications & Review Dates

A real microfinance lender with **four developers and no dedicated security specialist** cannot fix every gap simultaneously without halting product delivery. Under **ISO/IEC 27001:2022 Clause 6.1.3**, the two risks below are **formally accepted** with explicit business rationale, compensating controls, named owners, and hard review dates.

### Accepted Risk 1: `R-18` — Production-Only Configuration Drift Not Tested in Staging (`DL-001`)

| Field | Record |
| --- | --- |
| **Risk ID & Source** | `R-18` · Decision Log `DL-001` |
| **Treatment Decision** | **Accept** *(Residual Scope Risk)* |
| **Approving / Owner Role** | Board Representative / Tech Lead *(delegated for Case Study CS-501)* |
| **Acceptance Date** | 25 December 2026 |
| **Mandatory Review Date** | **31 March 2027** *(post-remediation Q1 review)* |

**Written Justification:**\
Running active exploratory security tests against live production during the platform's first-ever assessment creates an unacceptable risk of exposing real borrower PII or causing loan-repayment downtime for **40,000 borrowers** (`ISO 27001 A.5.34`, `A.8.31`, `A.8.34`). Accepting the residual risk that a production-only configuration drift (such as a live WAF rule, edge TLS cipher, or live CORS header) is not caught during Tasks 1–4 is the safer, audit-defensible trade-off.

**Compensating Controls Active Until Review:**

1. **Configuration Parity Diff:** Developers maintain a staging-vs-production configuration checklist covering TLS headers, CORS policies, and rate-limit settings (`CM-12`, `A.8.9`).
2. **Scheduled Passive Production Check:** After Tier 1–2 staging findings are patched and verified, run strictly read-only, non-destructive header/TLS/log checks against production under change-management approval prior to the **31 March 2027** review.

---

### Accepted Risk 2: `R-17` — Deferred Automated DAST / Pre-Release Injection Pipeline (`CM-09`)

| Field | Record |
| --- | --- |
| **Risk ID & Source** | `R-17` · Control Matrix `CM-09` (`MOD-03`, `ISO 27001 A.8.29`, `NIST ID.RA-01`) |
| **Treatment Decision** | **Accept** *(90-Day Time-Bound Acceptance)* |
| **Owner Role** | Tech Lead |
| **Acceptance Date** | 25 December 2026 |
| **Mandatory Review Date** | **07 April 2027** *(90 days after assessment window closes)* |

**Written Justification:**\
Setting up and tuning an automated Dynamic Application Security Testing (DAST) pipeline in CI/staging takes significant developer capacity that would directly delay patching **Tier 1 and Tier 2 live vulnerabilities** (`R-01` through `R-08`). For a four-developer team shipping features while responding to a competitor breach, **fixing known SQLi, IDOR, secret-exposure, and BOLA risks first delivers far higher attacker-gain reduction** than automating regression tests for an unpatched codebase.

**Compensating Controls Active Until Review:**

1. **PR Security Checklist:** Every pull request touching user inputs or SQL queries uses a 3-point checklist (parameterized query, output encoding, ownership check) before merge.
2. **Manual Staging Smoke Check:** Re-run `TP-05` and `TP-06` manually before major monthly releases until automated CI scanning is re-evaluated on **07 April 2027**.

---

## 4. Summary Statistics & Traceability Check

### By Treatment Decision

| Treatment Decision | Count | Risk IDs |
| --- | --- | --- |
| **Mitigate** | **16** | `R-01`–`R-16` |
| **Accept** | **2** | `R-17` *(90-day time-bound)*, `R-18` *(*`DL-001` *scope trade-off)* |
| **Transfer / Avoid** | **0** | Cyber-liability insurance noted as a board-level option for Task 6; avoiding digital lending is not viable. |
| **Total** | **18** | Matches `8 Missing + 9 Partial (GRC-CMM-001) + 1 Residual (DL-001)` |

### By Attacker-Gain Tier

| Tier | Count | Share | Remediation Wave (4-Developer Team) |
| --- | --- | --- | --- |
| **Tier 1 — Full Platform & Fraud Control** | 3 | 17% | **Wave 1 (Jan 2027):** Immediate — `R-01` to `R-03` |
| **Tier 2 — Bulk Borrower Data Extraction** | 5 | 28% | **Wave 2 (late Jan–Feb 2027):** High Priority — `R-04` to `R-08` |
| **Tier 3 — Account Takeover & Scraping** | 5 | 28% | **Wave 3 (Feb 2027):** Scheduled Sprints — `R-09` to `R-13` |
| **Tier 4 — Blindness, Drift & Regression** | 5 | 28% | **Wave 4 (Mar–Apr 2027):** Hardening + Reviews — `R-14` to `R-18` |

### Control-Matrix Traceability Check

- Every `Missing` **(8/8)** row from `04-control-mapping-matrix.md` (`CM-04`, `CM-06`, `CM-08`, `CM-09`, `CM-11`, `CM-14`, `CM-15`, `CM-18`) is tracked in this register.
- Every `Partial` **(9/9)** row (`CM-01`, `CM-02`, `CM-03`, `CM-05`, `CM-07`, `CM-10`, `CM-12`, `CM-13`, `CM-16`) is tracked in this register.
- `CM-17` **(**`Present` **— TLS/HTTPS on Mobile API)** is intentionally **not** listed as an open risk; baseline transport encryption will be confirmed during Task 4 (`TP-09`).
- `DL-001` **Residual Risk** (`Production-only configuration drift`) is formally tracked and accepted as `R-18`.

---

## 5. How This Register Feeds Tasks 4, 5, and 6

- **Task 4 (Evidence Pack):** Every risk `R-01`–`R-16` maps to a named `TP-01`–`TP-09` test capture or checklist under `evidence/<module-id>/` so findings can be reproduced by developers.
- **Task 5 (Policy Set & Developer Backlog):** Developers pull `Mitigate` items strictly in **Rank order (**`R-01` **→** `R-16`**)** alongside ongoing product work; accepted risks stay visible with review dates instead of being silently ignored.
- **Task 6 (Board Summary):** The board sees **what attackers gain if unpatched** (Tier 1–2 borrower PII & funds), **what the team is fixing first**, and **which two trade-offs are formally accepted**.

---

*Document History:* `v1.0` *— 25 December 2026 — Initial attacker-gain risk register with treatment decisions and written risk acceptances prepared by Md Ashikur Rahman.*
