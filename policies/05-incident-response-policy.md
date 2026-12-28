# Policy 05 — Incident Response Policy

| Owner | Applies To | Review Cycle | Standards |
| :--- | :--- | :--- | :--- |
| Tech Lead (+ Board Contact) | All 4 developers & operations lead | Every 6 months (1 tabletop/year) | ISO 27001 `A.5.24`–`A.5.28` · NIST `RS.MA`, `RS.MI`, `RC.RP` |

## Purpose
Give a small team a clear, calm checklist if something goes wrong—such as a leaked API key, a suspicious login spike, or a borrower reporting another person's loan record.

## Roles During an Incident
- **Incident Lead (Tech Lead):** Coordinates steps, approves emergency fixes, logs timeline.
- **Technical Responder (On-call Backend Dev):** Rotates keys, blocks abusive IPs, pulls logs.
- **Comms Contact (Operations / Board Lead):** Handles borrower or regulator communication if PII is confirmed exposed.

## 5-Step Response Playbook
1. **Flag & Triage (within 30 min):** Post a brief alert in the team emergency channel with *what happened*, *when*, and *what module is affected*. Classify as **P1** (live keys, mass PII exposure, or payment abuse) or **P2** (isolated bug or suspicious probe).
2. **Contain First (within 2 hours for P1):** Stop the bleeding before digging deep—rotate leaked secrets, revoke compromised sessions/tokens, disable the affected endpoint, or block abusive IPs (`429`/firewall).
3. **Preserve Evidence:** Save relevant log excerpts (`event`, `actor_id`, `source_ip`, timestamps) and request samples in a restricted folder. Do **not** delete or overwrite logs.
4. **Fix & Verify:** Patch the root cause via PR, verify against the matching `TP-XX` test in staging, and restore normal service.
5. **Short Post-Mortem (within 5 business days):** Write a 1-page blameless note: root cause, borrower impact (if any), timeline, and 1–3 backlog tickets (`SEC-XX`) to stop it recurring.

## Exceptions & Maintenance
Run one 30-minute tabletop walk-through per year (e.g., *"a developer accidentally pushes a staging key"*). Update emergency contacts and this policy whenever team roles change.
