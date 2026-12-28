# Policy 01 — Access Control Policy

| Owner | Applies To | Review Cycle | Standards |
| :--- | :--- | :--- | :--- |
| Tech Lead | All 4 developers, ops staff, web & Android API | Every 6 months (or after team change) | ISO 27001 `A.5.15`, `A.8.2`, `A.8.3`, `A.8.5` · NIST `PR.AA-01/03/05` |

## Purpose
Keep borrower **national IDs, bank details, and repayment histories** private by making sure every person and app request can only touch data it owns or needs.

## Rules (What We Actually Do)
1. **Check ownership on the server, never just the UI.** Every borrower/loan endpoint must verify `record.owner_user_id == session.user_id` before returning or editing data (`CM-04`, `CM-18`). Hiding a button in the web or Android app is not access control.
2. **Deny by default.** Non-public API routes require explicit backend role middleware (`borrower`, `loan_officer`, `admin`). No route is open unless it is explicitly listed as public (`CM-05`).
3. **Protect admin & loan-approval access.** Admin accounts require **MFA**, unique personal logins (never shared passwords), and least-privilege roles. Review who has admin/repo access once per quarter (`CM-06`, `CM-10`).
4. **Slow down guessing.** Apply per-IP and per-account rate limiting on login endpoints (temporary lockout/backoff after 5 failed attempts) and short-lived, single-use password-reset tokens (15-min expiry) (`CM-01`, `CM-02`).
5. **Kill sessions properly.** Cookies use `HttpOnly`, `Secure`, and `SameSite`. Logging out invalidates the session server-side (`CM-02`, `CM-03`).
6. **Offboard same day.** When someone leaves or changes role, revoke GitHub, cloud, staging, and admin access the same day.

## Exceptions & Maintenance
Any temporary exception needs a written note in `docs/03-decision-log.md` with an owner and review date. Changes to this policy go through a normal pull request reviewed by the Tech Lead.
