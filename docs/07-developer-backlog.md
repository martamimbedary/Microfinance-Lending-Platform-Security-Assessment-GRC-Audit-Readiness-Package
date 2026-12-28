# 07 — Developer Action Backlog (4-Person Engineering Team)

| Document Control | Value |
| :--- | :--- |
| **Document ID** | `GRC-BL-001` |
| **Version** | `1.0` |
| **Client / Case Study** | Ezitech — Industry Case Study `CS-501` (Fictional Microfinance Lender) |
| **Prepared By** | Md Ashikur Rahman |
| **Date** | 26 December 2026 |
| **Parent Documents** | [`05-risk-register.md`](05-risk-register.md) (`GRC-RR-001`), [`06-findings-register.md`](06-findings-register.md) (`GRC-FR-001`), [`policies/`](../policies/) |
| **Companion Export** | [`07-developer-backlog.csv`](07-developer-backlog.csv) |
| **Team Capacity Assumption** | 4 developers × 10 working days (2-week sprint) = **40 dev-days total** |

---

## 1. Why the Backlog Is Split Into *This Sprint* vs. *Next Quarter*

A four-person team that still has to ship borrower features **cannot absorb 25 dev-days of security fixes in a single sprint** without stalling product delivery and inviting rushed regressions.

- **Sprint Cap Rule (~25% of capacity):** Security remediation is capped at **10 dev-days per 2-week sprint**, leaving **30 dev-days (75%)** for planned web and Android product work.
- **This Sprint (`SEC-01`–`SEC-05` = `9.5 dev-days`):** Contains all **Tier 1** full-platform/fraud risks (`R-01`–`R-03`, including confirmed finding `F-03`) plus the top two **Tier 2** bulk-PII extraction risks (`R-04` including confirmed finding `F-02`, and `R-05`). Fixing these five removes the highest attacker gain immediately.
- **Next Quarter (`SEC-06`–`SEC-16` = `15.5 dev-days`):** Schedules the remaining **11** open risks (`R-06`–`R-16`, including `F-01`) across Q1 sprints at the same steady 25% pace (~1.5–2 sprints of security capacity).
- **Accepted Risks (`R-17`, `R-18`):** Not turned into coding tickets right now; tracked in Section 4 as dated review reminders with compensating controls.

---

## 2. This Sprint — Immediate Priority *(5 Tickets · 9.5 Dev-Days / 10-Day Cap)*

| Ticket | Priority | Risk / Finding | Control Closed | Title | Owner Role | Effort | Acceptance Criteria |
| :---: | :---: | :--- | :--- | :--- | :--- | :---: | :--- |
| **`SEC-01`** | **P0** | `R-01` *(Rank 1)* | `CM-11` (`A.8.12` / `PR.DS-01`) | Rotate suspected keys & add Git secret scanning | Backend / DevOps Lead | `2.0d` (`L`) | 1) Any exposed DB/SMS/payment keys rotated and moved to env/vault.<br>2) `.env` excluded in `.gitignore`.<br>3) `gitleaks` (or equivalent) pre-commit/CI check blocks dummy keys. |
| **`SEC-02`** | **P0** | `R-02` / **`F-03`** *(Rank 2)* | `CM-07` (`A.8.28` / `PR.PS-06`) | Parameterize SQL queries & suppress DB errors | Backend Lead | `2.0d` (`L`) | 1) Login, search, and loan queries use parameterized bindings/ORM.<br>2) Verbose `SQLITE_ERROR`/SQL text hidden from responses.<br>3) Re-running `TP-05` (`F-03`) returns generic `HTTP 401`. |
| **`SEC-03`** | **P0** | `R-03` *(Rank 3)* | `CM-06` (`A.8.2` / `PR.AA-05`) | Lock down admin & loan-approval access + MFA | Tech Lead | `1.5d` (`M`) | 1) Admin/loan-officer endpoints require explicit privileged role.<br>2) MFA enabled on all admin accounts.<br>3) Written list of privileged users approved for quarterly review. |
| **`SEC-04`** | **P0** | `R-04` / **`F-02`** *(Rank 4)* | `CM-04` (`A.5.15` / `PR.AA-05`) | Enforce server-side ownership checks (fix IDOR) | Backend Dev A | `2.0d` (`L`) | 1) Every `/api/loans/{id}` and borrower endpoint checks `owner_user_id == session.user_id`.<br>2) Re-running `TP-03` (`F-02`) as `borrower_a` for `loan_id=1002` returns `HTTP 403`/`404`. |
| **`SEC-05`** | **P1** | `R-05` *(Rank 5)* | `CM-18` (`A.8.3` / `PR.AA-05`) | Enforce Mobile API ownership & JSON field minimization | Mobile / API Dev | `2.0d` (`L`) | 1) Android API endpoints enforce object-level ownership (BOLA fix).<br>2) Responses use explicit DTO allow-lists (no unused national ID/bank fields).<br>3) Verified via `TP-09` JSON inspection. |

---

## 3. Next Quarter — Planned Remediation *(11 Tickets · 15.5 Dev-Days)*

| Ticket | Priority | Risk / Finding | Control Closed | Title | Owner Role | Effort | Acceptance Criteria |
| :---: | :---: | :--- | :--- | :--- | :--- | :---: | :--- |
| **`SEC-06`** | **P1** | `R-06` *(Rank 6)* | `CM-05` (`A.8.3` / `PR.AA-05`) | Move RBAC enforcement to backend middleware | Backend Dev A | `1.5d` (`M`) | Deny-by-default role middleware protects all staff routes; `TP-04` vertical check returns `HTTP 403`. |
| **`SEC-07`** | **P1** | `R-07` *(Rank 7)* | `CM-15` (`A.5.34` / `PR.DS-01`) | Add central PII & token redaction filter for logs | Backend Dev B | `1.5d` (`M`) | Redaction middleware strips `Authorization`/JWTs, passwords, national IDs, and bank numbers before log write; verified with `TP-08`. |
| **`SEC-08`** | **P1** | `R-08` *(Rank 8)* | `CM-12` (`A.8.9` / `PR.PS-01`) | Separate staging & prod secrets + parity checklist | DevOps / Backend Lead | `1.0d` (`S`) | Staging and prod use distinct DB/API/JWT credentials; `.env.example` committed with blank values; parity checklist documented. |
| **`SEC-09`** | **P2** | `R-09` / **`F-01`** *(Rank 9)* | `CM-01` (`A.8.5` / `PR.AA-03`) | Add login rate limiting & temporary lockout | Backend Dev B | `1.5d` (`M`) | Login endpoint throttles/locks after 5 failed attempts per IP/account; re-running `TP-01` (`F-01`) triggers `HTTP 429` or lockout. |
| **`SEC-10`** | **P2** | `R-10` *(Rank 10)* | `CM-02` (`A.5.17` / `PR.AA-01`) | Harden password-reset tokens & logout revocation | Backend Dev B | `1.5d` (`M`) | Reset tokens are random, single-use, 15-min TTL with generic responses; logout revokes session server-side; verified with `TP-02`. |
| **`SEC-11`** | **P2** | `R-11` *(Rank 11)* | `CM-03` (`A.8.24` / `PR.DS-02`) | Set secure cookie flags & pin JWT validation | Backend Dev B | `1.5d` (`M`) | Cookies set `HttpOnly`, `Secure`, `SameSite`; JWTs expire promptly with explicit algorithm pinning; verified with `TP-01`. |
| **`SEC-12`** | **P2** | `R-12` *(Rank 12)* | `CM-08` (`A.8.26` / `PR.PS-06`) | Add output encoding & baseline CSP header | Frontend / Web Dev | `2.0d` (`L`) | Search/profile/feedback fields HTML-encode untrusted text; baseline `Content-Security-Policy` active; verified with `TP-06`. |
| **`SEC-13`** | **P2** | `R-13` *(Rank 13)* | `CM-16` (`A.8.20` / `PR.IR-01`) | Add rate limits on Android lookup & repayment APIs | Mobile / API Dev | `1.0d` (`S`) | Per-IP/user rate limits return `HTTP 429` on bursts against lookup/repayment endpoints; verified with `TP-09`. |
| **`SEC-14`** | **P3** | `R-14` *(Rank 14)* | `CM-10` (`A.8.4` / `PR.AA-05`) | Enable `main` branch protection, PR reviews & 2FA | Tech Lead | `0.5d` (`S`) | Direct pushes to `main` blocked; 1 peer review required; 2FA verified for all 4 developers; screenshot saved to `evidence/MOD-04/`. |
| **`SEC-15`** | **P3** | `R-15` *(Rank 15)* | `CM-14` (`A.8.16` / `DE.CM-09`) | Configure two low-noise security alerts | Backend Lead | `1.5d` (`M`) | Email/Slack alerts fire on >20 failed logins/5 min and >15 `403`/`500` events/5 min; runbook saved for team. |
| **`SEC-16`** | **P3** | `R-16` *(Rank 16)* | `CM-13` (`A.8.15` / `PR.PS-04`) | Standardize structured JSON audit logs | Backend Dev B | `2.0d` (`L`) | Auth, `403`, loan-approval, and repayment logs emit UTC `timestamp`, `actor_id`, `action`, `resource_id`, `outcome`, `source_ip`; verified with `TP-08`. |

---

## 4. Accepted Risks — Scheduled Review Reminders *(Not Open Tickets)*

| Risk ID | Control / Source | Status | Compensating Control Active | Mandatory Review Date | Owner Role |
| :---: | :--- | :---: | :--- | :---: | :--- |
| **`R-17`** | `CM-09` (`A.8.29` / `ID.RA-01`) | **Accept** *(90-Day)* | 3-point PR security checklist (`policies/04-secure-sdlc-policy.md`) + manual `TP-05`/`TP-06` smoke checks before monthly releases | `07 Apr 2027` | Tech Lead |
| **`R-18`** | `DL-001` *(Staging-only trade-off)* | **Accept** *(Scope)* | Staging-vs-production config parity diff + passive read-only prod TLS/header check after Wave 1 fixes | `31 Mar 2027` | Board / Tech Lead |

---

## 5. Summary Roll-Up

| Bucket | Tickets | Total Effort | % of One 2-Week Sprint (40d) | Target Window |
| :--- | :---: | :---: | :---: | :--- |
| **This Sprint** (`SEC-01`–`SEC-05`) | 5 | **9.5 dev-days** | **23.8%** *(under 25% cap)* | Jan 2027 (Sprint 1) |
| **Next Quarter** (`SEC-06`–`SEC-16`) | 11 | **15.5 dev-days** | Spread across Q1 sprints | late Jan – Mar 2027 |
| **Total Open (`Mitigate`)** | **16** | **25.0 dev-days** | — | Matches `R-01`–`R-16` (100%) |

---

*Document History: `v1.0` — 26 December 2026 — Initial Task 5 developer action backlog prepared by Md Ashikur Rahman.*
