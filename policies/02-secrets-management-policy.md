# Policy 02 — Secrets Management Policy

| Owner | Applies To | Review Cycle | Standards |
| :--- | :--- | :--- | :--- |
| Backend / DevOps Lead | All 4 developers, CI/CD, Git repos | Every 6 months (or after any leak) | ISO 27001 `A.5.17`, `A.8.9`, `A.8.12`, `A.8.24` · NIST `PR.DS-01/02`, `PR.PS-01` |

## Purpose
Stop database passwords, SMS/OTP keys, payment API keys, and Android signing keys from leaking into Git history, laptops, or logs where one leak exposes all **40,000 borrowers**.

## Rules (What We Actually Do)
1. **Zero secrets in Git.** Never commit API keys, DB connection strings, JWT signing secrets, `.env` files, or keystores to any branch or comment. Keep `.env` in `.gitignore` and commit only `.env.example` with blank placeholders (`CM-11`).
2. **Use a secret manager / env injection.** Store runtime secrets in the platform's encrypted environment variables or secrets vault—never hardcoded in source files or shared in chat/email.
3. **Separate staging from production.** Staging and production must never share database credentials, payment API keys, or JWT signing secrets (`CM-12`, `DL-001`).
4. **Scan before pushing.** Run a lightweight secret scanner (e.g., `gitleaks` pre-commit hook or CI check) so accidental keys are blocked before reaching `main`.
5. **Rotate if exposed — don't just delete.** Deleting a secret in a new commit leaves it in Git history. Treat any committed key as burned: rotate it immediately, revoke the old key, and scrub history if needed.
6. **Protect the Android signing key.** Store release keystore credentials offline/in encrypted CI secrets only, never on shared dev folders.

## Exceptions & Maintenance
If a secret is accidentally pushed, notify the Tech Lead right away and follow `05-incident-response-policy.md`. Update this policy by PR whenever we adopt a new cloud service or payment provider.
