# Policy 04 — Secure SDLC Policy

| Owner | Applies To | Review Cycle | Standards |
| :--- | :--- | :--- | :--- |
| Tech Lead | All 4 developers, web & Android repos | Every 6 months | ISO 27001 `A.8.4`, `A.8.26`, `A.8.28`, `A.8.29`, `A.8.31` · NIST `PR.PS-06`, `ID.RA-01` |

## Purpose
Build basic security habits into normal pull requests so our four-person team can keep shipping features while preventing SQL injection, XSS, IDOR, and broken APIs from returning.

## Rules (What We Actually Do)
1. **Protect `main`.** No direct pushes to `main`. Every change requires a pull request, **1 peer review**, and GitHub 2FA enabled for all collaborators (`CM-10`).
2. **Use the 3-point PR security check.** Whenever a PR touches user input, database queries, or borrower/loan endpoints, reviewer confirms:
   - **Parameterized SQL / ORM bindings** — zero string-concatenated queries (`CM-07`).
   - **Output encoding & basic CSP** — user input is never rendered as raw HTML (`CM-08`).
   - **Ownership check & minimal JSON** — endpoint checks `owner_user_id` and returns only fields the screen needs (`CM-04`, `CM-18`).
3. **Never test on production.** Run experiments and verification checks on an isolated staging copy or local lab with **synthetic borrower data only** (`DL-001`, `A.8.31`, `A.8.33`).
4. **Keep dependencies tidy.** Review and patch critical dependency alerts monthly when doing routine maintenance.
5. **Track security fixes like normal work.** Reference the `SEC-XX`, `CM-XX`, or `R-XX` ID in PR titles/descriptions and confirm the test plan (`TP-XX`) passes before closing the ticket.

## Exceptions & Maintenance
Automated DAST scanning in CI (`CM-09` / `R-17`) is currently deferred for 90 days (review **07 Apr 2027**); manual PR checks and pre-release `TP-05`/`TP-06` smoke tests cover the gap until then. Policy updates go through a standard PR.
