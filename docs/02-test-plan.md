# 02 — Staging-Copy Security Test Plan

| Document Control | Value |
| --- | --- |
| **Document ID** | `GRC-TP-001` |
| **Version** | `1.0` |
| **Standard Alignment** | ISO/IEC 27001:2022 Annex A.8.29 (*Security testing in development and acceptance*), A.8.8, A.8.31, A.8.33, A.8.34 |
| **Prepared By** | Md Ashikur Rahman |
| **Date** | 20 December 2026 *(pre-testing)* |
| **Parent Authorisation** | `01-scope-and-authorisation.md` (`GRC-AUTH-001`) |

---

## 1. Testing Approach & Constraints

In alignment with **ISO/IEC 27001:2022 Annex A.8.29** and **A.8.34**, this test plan defines the planned test cases, lab environments, inputs/checks, non-destructive pass/fail criteria, and expected evidence artifacts for all **six core modules** before testing begins.

- **Allowed Targets Only:** Local **OWASP Juice Shop** instance, **PortSwigger Web Security Academy** (free labs), and a local synthetic Git repository created by the tester.
- **Data Rule (**`Annex A.8.33`**):** Only self-generated synthetic borrower/loan accounts (e.g., `borrower_a@lab.local`, `borrower_b@lab.local`) are used.
- **Execution Rule (**`Annex A.8.34`**):** All tests are non-destructive and reversible. High-volume automated flooding is prohibited.

---

## 2. Core Module Test Plan Matrix

| Test ID | Core Module | Planned Test Case (Non-Destructive) | Lab / Practice Environment | Expected Evidence Produced | Pass / Fail Criteria (ISO/IEC 27001:2022) | Primary Annex A Control(s) |
| --- | --- | --- | --- | --- | --- | --- |
| `TP-01` | **Authentication & Session (**`MOD-01`**)** | Test login session token entropy, cookie flags (`HttpOnly`, `Secure`, `SameSite`), logout server-side invalidation, and brute-force/rate-limit handling using two synthetic accounts. | OWASP Juice Shop (local) & PortSwigger Web Security Academy (Auth labs) | Sanitized HTTP login/logout request-response captures; token/cookie header screenshot; replay test result log. | **Pass:** Tokens expire/invalidate on logout, secure flags set, brute-force throttled. **Fail:** Reusable post-logout token or missing cookie flags. | A.5.17, A.8.5, A.8.24 |
| `TP-02` | **Authentication & Session (**`MOD-01`**)** | Verify password reset flow does not leak reset tokens in responses, URLs, or error messages and enforces single-use expiry. | PortSwigger Web Security Academy (Auth labs) | Request/response capture of password reset request and confirmation step. | **Pass:** Token unpredictable, single-use, short TTL, no user enumeration. **Fail:** Predictable/reusable token or account enumeration. | A.5.17, A.8.5 |
| `TP-03` | **Authorisation & IDOR (**`MOD-02`**)** | Authenticate as synthetic `borrower_a` and attempt to read a loan/profile resource ID belonging to synthetic `borrower_b` (horizontal privilege check). | OWASP Juice Shop (local) & PortSwigger Web Security Academy (Access Control labs) | Side-by-side HTTP request/response captures comparing `borrower_a` requesting own ID vs. `borrower_b` ID; status codes (`403`/`404` vs. `200`). | **Pass:** Server enforces ownership and returns `403 Forbidden`/`404`. **Fail:** `200 OK` returns another borrower's synthetic record. | A.5.15, A.8.3 |
| `TP-04` | **Authorisation & IDOR (**`MOD-02`**)** | Verify low-privileged borrower token cannot invoke administrative or loan-approval endpoints (vertical privilege escalation check). | OWASP Juice Shop (local) & PortSwigger Web Security Academy (Access Control labs) | HTTP capture of admin endpoint request with borrower JWT/cookie; response header and body excerpt. | **Pass:** Administrative actions denied server-side (`403`). **Fail:** Borrower accesses or triggers admin function. | A.5.15, A.8.2, A.8.3 |
| `TP-05` | **Injection (**`MOD-03`**)** | Submit benign, non-destructive SQL injection test probes (e.g., single-quote syntax check, harmless boolean comparison) in login and search fields to detect unsanitized queries. | OWASP Juice Shop (local) & PortSwigger Web Security Academy (SQLi labs) | Request/response captures showing baseline vs. probe response; error message screenshot (if verbose SQL errors appear). | **Pass:** Parameterized queries handle input safely with generic error. **Fail:** SQL syntax error leak, auth bypass, or extra records returned. | A.8.26, A.8.28, A.8.29 |
| `TP-06` | **Injection (**`MOD-03`**)** | Submit harmless reflected/stored XSS marker payload (e.g., benign HTML/JS indicator without exfiltration) into search and feedback inputs. | OWASP Juice Shop (local) & PortSwigger Web Security Academy (XSS labs) | HTTP response showing whether input is HTML-encoded or executed; browser screenshot of marker behavior. | **Pass:** Input properly encoded/sanitized and CSP restricts script execution. **Fail:** Unencoded markup/script renders in DOM. | A.8.26, A.8.28, A.8.29 |
| `TP-07` | **Secrets & Git History (**`MOD-04`**)** | Scan a local synthetic demo repository and simulated commit history (seeded with dummy API keys and `.env` mistakes) using pattern checks / `git log -p` / secret-scanning tools. | Intern's own local Git repo (synthetic dummy secrets only) | CLI scan output excerpt (with dummy values redacted in report); list of file paths/commits flagged; remediation `.gitignore` snippet. | **Pass:** Zero hardcoded credentials in tracked files or commit history; `.env` excluded. **Fail:** Active/dummy secret committed to history. | A.5.17, A.8.4, A.8.9, A.8.12 |
| `TP-08` | **Logging & Monitoring (**`MOD-05`**)** | Trigger synthetic failed login, successful login, and unauthorized `403` access events; inspect application/lab logs for required audit fields (timestamp, actor, action, outcome, source IP) and absence of PII/passwords. | OWASP Juice Shop (local) / local structured log sample | Annotated log excerpt (JSON/text) showing captured fields and highlighting any missing events or leaked secrets/tokens. | **Pass:** Security events logged with synchronized timestamps and zero secrets/PII. **Fail:** Missing failed-auth/403 events or plaintext passwords/tokens logged. | A.8.15, A.8.16, A.8.17 |
| `TP-09` | **Mobile API (**`MOD-06`**)** | Inspect API endpoints simulating the Android client for missing authentication, excessive data exposure in JSON responses, broken object-level authorization (BOLA), and missing rate limiting headers. | OWASP Juice Shop REST API (`/rest/*`, `/api/*` local) | Annotated JSON request/response captures comparing returned fields against UI-needed fields; rate-limit test summary (small bounded request burst, e.g., 5–10 requests). | **Pass:** Auth enforced on all non-public endpoints, minimal fields returned, TLS/HSTS expected, rate limit active. **Fail:** Unauthenticated data dump or excess PII fields in JSON. | A.8.3, A.8.5, A.8.20, A.8.24, A.8.26 |

---

## 3. Evidence Packaging Standards (Preparing for Task 4)

To ensure traceability for **ISO/IEC 27001:2022 Annex A.8.29** and **A.5.33**, every artifact generated during test execution will follow a consistent naming and metadata pattern:

```text
evidence/<module-id>/<test-id>_<short-description>_<YYYY-MM-DD>.<ext>
```

Each evidence item will record:

1. **Test ID & Module** (e.g., `TP-03 / MOD-02`)
2. **Environment & Data Confirmation** (`local OWASP Juice Shop`, synthetic data only)
3. **Timestamp (UTC+06:00)**
4. **Reproducible Steps** (concise enough for one of the four developers to verify and re-test after patching)
5. **ISO/IEC 27001:2022 Control Reference**

---

## 4. Planned Test Schedule (Mapped to Overall Project Plan)

| Phase | Target Dates | Activities |
| --- | --- | --- |
| Pre-Testing Governance (Task 1) | 20 Dec 2026 | Finalise scope, authorisation, sign-off, test plan, and decision log (`DL-001`). |
| Control Mapping & Risk Register (Tasks 2–3) | 21 Dec – 28 Dec 2026 | Map ISO 27001 Annex A & NIST CSF controls; build attacker-gain risk register. |
| Lab Execution & Evidence Capture (Task 4) | 29 Dec 2026 – 02 Jan 2027 | Execute `TP-01` through `TP-09` strictly inside local/free labs; assemble findings register. |
| Remediation Backlog & Handover (Tasks 5–6) | 03 Jan – 07 Jan 2027 | Produce policy set, 4-developer backlog, 2-page board summary, GitHub Pages site, and demo video. |

---

*Document History:* `v1.0` *— 20 December 2026 — Initial test plan mapping all six modules to non-destructive lab tests, expected evidence, and ISO/IEC 27001:2022 controls.*
