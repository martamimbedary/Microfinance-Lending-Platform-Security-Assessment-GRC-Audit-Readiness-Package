# Policy 03 — Logging and Monitoring Policy

| Owner | Applies To | Review Cycle | Standards |
| :--- | :--- | :--- | :--- |
| Backend Lead | Backend API, auth service, Android gateway | Every 6 months | ISO 27001 `A.8.15`, `A.8.16`, `A.8.17`, `A.5.34` · NIST `PR.PS-04`, `DE.CM-09`, `PR.DS-01` |

## Purpose
Give a four-person team enough visibility to spot brute-force attacks, IDOR scraping, or unauthorized loan changes quickly—without turning logs into a second copy of sensitive borrower data.

## Rules (What We Actually Do)
1. **Log security-critical events in structured JSON.** Every log entry for these events records `timestamp` (UTC), `actor_id`, `action`, `resource_id`, `outcome`, and `source_ip` (`CM-13`):
   - Login success, login failure, logout, and password-reset requests
   - Access denied (`403`) and missing/invalid auth (`401`) events
   - Loan approvals, disbursement updates, and repayment edits
2. **Never log PII or secrets.** Strip or mask **national ID numbers, bank account numbers, passwords, reset tokens, and `Authorization` / JWT headers** through a central redaction filter before logs are written (`CM-15`).
3. **Use simple alerts, not a SOC.** Start with two low-noise email/Slack alerts from existing platform logs (`CM-14`):
   - **Brute-force spike:** >20 failed logins from one IP or account within 5 minutes.
   - **Scraping / probe spike:** >15 `403` responses or `500` DB errors from one actor within 5 minutes.
4. **Retain and protect logs.** Keep security logs for at least 90 days in read-only/append-only storage restricted to developers/ops who need them. Do not edit or wipe logs during debugging.
5. **Sync clocks.** Use UTC (`ISO-8601`) timestamps across web and API servers so incident timelines line up (`A.8.17`).

## Exceptions & Maintenance
Review alert thresholds once per quarter to cut false alarms so the team keeps reading them. Update this policy via PR when adding new logging tools or payment integrations.
