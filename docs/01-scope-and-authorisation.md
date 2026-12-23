# 01 — Scope and Authorisation Statement

| Document Control | Value |
| :--- | :--- |
| **Document ID** | `GRC-AUTH-001` |
| **Version** | `1.0` |
| **Standard Alignment** | ISO/IEC 27001:2022 (Clauses 4.3, 6.1.2, 6.1.3; Annex A.5.15, A.5.31, A.5.33, A.5.34, A.5.35, A.5.37, A.8.2–A.8.5, A.8.8, A.8.15, A.8.24, A.8.25, A.8.28, A.8.29, A.8.31–A.8.34) |
| **Client / Case Study** | Ezitech — Industry Case Study `CS-501` (Fictional Microfinance Lender) |
| **Prepared By** | Md Ashikur Rahman  |
| **Effective / Issue Date** | **20 December 2026**  |
| **Testing Window** | 21 December 2026 – 07 January 2027 |
| **Classification** | Internal — Sample Data Only |

---

## 1. Purpose and ISO/IEC 27001:2022 Mandate

This document establishes formal written scope, boundaries, and authorisation prior to executing any security testing for the fictional microfinance lender described in Ezitech case study `CS-501` (40,000 borrowers, web platform, and Android application).

Under **ISO/IEC 27001:2022**, structured scoping and pre-testing authorisation directly satisfy:

- **Clause 4.3 (Determining the scope of the ISMS):** Clearly defines the boundaries and applicability of systems and modules inside the assessment.
- **Annex A.8.34 (Protection of information systems during audit testing):** Requires audit tests and assessment activities involving information systems to be planned, agreed, and controlled in advance to minimize disruption and protect data integrity.
- **Annex A.8.31 (Separation of development, test and production environments):** Enforces strict logical and operational separation so testing never touches production workloads.
- **Annex A.8.33 (Test information) & Annex A.5.34 (Privacy and protection of PII):** Requires test data to be appropriately selected, protected, and free of live borrower PII.
- **Annex A.5.37 (Documented operating procedures):** Ensures rules of engagement and escalation paths are recorded and accessible before testing starts.

---

## 2. Explicit Own-Lab & Sample-Data Declaration

> **MANDATORY LEGAL & SAFETY STATEMENT:**  
> All hands-on security testing conducted under this package is performed **exclusively** within the intern's **own isolated local laboratory** or **free, legal training platforms** — specifically **OWASP Juice Shop (running locally)** and **PortSwigger Web Security Academy (free labs)**.  
>  
> **All data used during testing is 100% synthetic, self-generated sample data.** No real microfinance lender, live production server, third-party platform, or real borrower record is ever accessed, scanned, or targeted.

---

## 3. In-Scope Modules

Testing is restricted to the six core functional modules representing the fictional lender's web platform and Android API:

| Module ID | Module Name | Scope Description | Primary ISO/IEC 27001:2022 Annex A Controls |
| :--- | :--- | :--- | :--- |
| `MOD-01` | **Authentication & Session Management** | Login mechanisms, password reset flows, session cookies/JWT lifecycle, token expiry, logout invalidation, and brute-force protection. | A.5.17, A.8.5, A.8.24 |
| `MOD-02` | **Authorisation & IDOR** | Horizontal and vertical access control checks, RBAC enforcement, loan/borrower object ID manipulation, and admin endpoint protection. | A.5.15, A.8.2, A.8.3 |
| `MOD-03` | **Injection** | Input validation and output encoding across web forms, search filters, query parameters, and JSON payloads (SQLi, XSS, command/API injection). | A.8.25, A.8.26, A.8.28, A.8.29 |
| `MOD-04` | **Secrets & Git History** | Simulated repository review, commit history inspection, `.env`/config files, hardcoded credentials, API keys, and signing secrets. | A.5.17, A.8.4, A.8.9, A.8.12, A.8.24 |
| `MOD-05` | **Logging & Monitoring** | Audit event capture for login/access/loan state changes, log format completeness, tamper resistance, and PII/secret leakage in logs. | A.8.15, A.8.16, A.8.17 |
| `MOD-06` | **Mobile API** | REST/JSON API endpoints used by the Android app, bearer token handling, TLS enforcement, excessive data exposure, and rate limiting. | A.8.3, A.8.5, A.8.20, A.8.24, A.8.26, A.8.28 |

---

## 4. Out-of-Scope Items

The following systems, assets, and actions are **strictly out of scope** and must **not** be tested:

1. **Production Infrastructure:** Any live web servers, production databases, backups, load balancers, or live borrower-facing Android builds.
2. **Real Personal or Financial Data:** Any genuine borrower names, national IDs, phone numbers, bank details, or loan histories (`Annex A.5.34`).
3. **Third-Party Services & Providers:** External payment gateways, SMS/OTP vendors, credit bureaus, app store consoles, and cloud provider infrastructure not controlled by the tester.
4. **Physical & Office Security:** Physical premises, hardware tokens, employee laptops, and network closets.
5. **Social Engineering:** Phishing, vishing, smishing, baiting, or impersonation of staff or borrowers.
6. **Denial of Service / High-Volume Flooding:** Automated stress tests, DDoS, or resource-exhaustion payloads designed to degrade availability.

---

## 5. Rules of Engagement (RoE)

### 5.1 Staging-Copy-Only Rule
- All test execution targets an **isolated staging copy** (represented in practice by local lab instances and authorized free training labs).
- If any test request inadvertently routes toward a non-lab or production-like host, testing stops immediately and the event is logged.
- Environment separation aligns with **ISO/IEC 27001:2022 Annex A.8.31**.

### 5.2 No-Destructive-Test Rule
- Tests must be **non-destructive and reversible** (`Annex A.8.34`).
- No `DROP`, `DELETE`, `TRUNCATE`, mass-overwrite, malware deployment, ransomware simulation, or permanent account lockout actions are permitted.
- Read-only proofs of concept (e.g., benign boolean checks, harmless marker strings, or viewing one synthetic test account's record from another synthetic test account) are used to validate findings.

### 5.3 Evidence Handling & Confidentiality
- Captured HTTP requests/responses, log excerpts, and screenshots must contain **only synthetic data**.
- Any simulated secrets discovered during `MOD-04` testing are redacted or truncated in public-facing reports (`Annex A.8.12`, `A.5.33`).
- All artifacts are stored inside this version-controlled repository (`docs/` and future `evidence/` folder) with clear timestamps.

### 5.4 Stop-Condition & Escalation Protocol
Testing halts immediately if:
- Unexpected data exposure beyond synthetic lab accounts is detected.
- Environment instability, crash loops, or data corruption occur.
- A test inadvertently exits the authorized lab/staging boundary.

---

## 6. Risk & Compliance Alignment Summary

| ISO/IEC 27001:2022 Control | How This Authorisation Satisfies It |
| :--- | :--- |
| **A.5.31 Legal, statutory, regulatory and contractual requirements** | Ensures testing only uses authorized labs and legal platforms, avoiding unauthorized computer access. |
| **A.5.33 Protection of records** | Establishes a versioned, dated, tamper-evident authorisation record before testing begins. |
| **A.5.34 Privacy and protection of PII** | Bans real borrower PII from all test environments and evidence packs. |
| **A.5.35 Independent review of information security** | Provides formal scope for an independent assessment following the competitor breach. |
| **A.8.29 Security testing in development and acceptance** | Defines structured security testing criteria before remediation verification. |
| **A.8.31 Separation of development, test and production environments** | Mandates the staging-copy-only boundary across all six modules. |
| **A.8.33 Test information** | Mandates synthetic, self-generated sample data for every test case. |
| **A.8.34 Protection of information systems during audit testing** | Enforces non-destructive rules, stop conditions, and pre-testing sign-off. |

---

## 7. Pre-Testing Authorisation & Sign-Off Block

By signing below, the tester confirms that they have read, understood, and will strictly follow this scope, the staging-only rule, the no-destructive-test rule, and the own-lab/sample-data restriction. **No active testing is permitted prior to this effective date.**

| Field | Tester (GRC Intern) |  |
| :--- | :--- | :--- |
| **Full Name** | Md Ashikur Rahman |
| **Role** | Cyber Security Intern (Assessor) | 
| **Authorisation Scope** | Six core modules (`MOD-01`–`MOD-06`), staging/local lab only | 
| **Signature** | *Md Ashikur Rahman* | 
| **Date** | **20 December 2026** |
| **Environment Confirmed** | Own local lab (OWASP Juice Shop) & PortSwigger Web Security Academy; synthetic data only |

---

*Document History: `v1.0` — 20 December 2026 — Initial pre-testing ISO/IEC 27001:2022–aligned scope and authorisation created by Md Ashikur Rahman.*
