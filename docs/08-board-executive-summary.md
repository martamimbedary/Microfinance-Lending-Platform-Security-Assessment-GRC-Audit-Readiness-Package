# 08 — Board-Level Executive Summary *(2 Pages)*

| Field | Value |
| :--- | :--- |
| **Prepared For** | Board of Directors — Fictional Microfinance Lender (Ezitech Case Study `CS-501`) |
| **Prepared By** | Md Ashikur Rahman *(Cyber Security Intern — GRC Readiness Lead)* |
| **Document ID** | `GRC-EXEC-001` · Version `1.0` · **29 December 2026** |
| **Platform Scope** | Web platform & Android mobile app · **40,000 borrowers** · 4 developers, no dedicated security specialist |
| **Assessment Basis** | Isolated staging-copy / local lab simulation using **synthetic sample data only** ([`DL-001`](03-decision-log.md)) |

---

## Page 1 — What We Found & What It Means for Borrowers

### Why This Matters Now
Following a recent breach at a competing microfinance lender, the board commissioned this platform's **first-ever security readiness assessment**. Our goal was not to interrupt lending operations, but to identify where an attacker could steal **borrower national IDs, bank account details, or repayment histories**—and build a practical fix plan a four-person engineering team can deliver while still shipping features.

### Snapshot of Assessment Results

| Metric | Result | Plain-Language Meaning |
| :--- | :---: | :--- |
| **Core Controls Mapped** | **18** (`1` Present · `9` Partial · `8` Missing) | Almost half of basic protective controls are missing across access control, injection defense, secrets, and monitoring ([`04-control-mapping-matrix.md`](04-control-mapping-matrix.md)). |
| **Risks Ranked by Attacker Gain** | **18** (`16` Mitigate · `2` Accept) | Ordered by what an attacker walks away with—not generic scanner scores—so engineers fix the highest-impact gaps first ([`05-risk-register.md`](05-risk-register.md)). |
| **Reproducible Lab Findings** | **3** (`F-01`, `F-02`, `F-03`) | Synthetic lab captures and logs prove weak login throttling, cross-account data reads (`IDOR`), and SQL injection login bypass ([`06-findings-register.md`](06-findings-register.md)). |
| **Practical Policies Written** | **5** (1 page each) | Plain-language rules for Access Control, Secrets, Logging, Secure SDLC, and Incident Response ([`policies/`](../policies/)). |
| **Sprint-Ready Backlog** | **16 tickets** (`9.5d` This Sprint · `15.5d` Q1) | Capped at **24%** of one 2-week sprint so product delivery continues ([`07-developer-backlog.md`](07-developer-backlog.md)). |

### Three Findings That Put Borrowers at Risk

1. **SQL Injection Login Bypass (`F-03` · Risk `R-02`, Rank 2 — *Tier 1*):** Crafted login text bypassed password verification and leaked database query structure. *Borrower impact:* In a live system, one flaw like this could expose **all 40,000 borrowers' national IDs, bank accounts, and repayment histories** or grant attacker admin access.
2. **Horizontal IDOR on Loan Records (`F-02` · Risk `R-04`, Rank 4 — *Tier 2*):** A logged-in borrower changed a numeric loan ID and read another synthetic borrower's profile, national ID, bank account, and overdue balance (`HTTP 200` instead of `403`). *Borrower impact:* Attackers could silently scrape borrower records one ID at a time without needing an admin password.
3. **Unthrottled Failed Logins (`F-01` · Risk `R-09`, Rank 9 — *Tier 3*):** Six rapid wrong passwords all returned `HTTP 401` with no lockout, rate limit, or alert. *Borrower impact:* Automated password-guessing campaigns can unlock individual borrower accounts unnoticed for days.

### Additional High-Impact Gaps Identified (No Live Data Touched)
Beyond the three lab proofs, our control review flagged **unscanned Git secrets (`R-01`, Rank 1)**, **missing admin/loan-approval MFA and access reviews (`R-03`, Rank 3)**, and **Android API over-exposure (`R-05`, Rank 5)** as top priorities for immediate sprint work.

---

## Page 2 — Fix Plan, Trade-Offs & Decisions Requested from the Board

### How Four Developers Fix This Without Stopping the Business
We intentionally did **not** hand the team a 200-page manual or dump 16 urgent tickets into one sprint. Instead, security work is capped at **~25% of team capacity (10 dev-days per 2-week sprint)**, leaving **75%** for borrower-facing product work:

- **This Sprint — Wave 1 (`SEC-01`–`SEC-05`, `9.5 dev-days`, Jan 2027):** Fix the five highest-gain risks—Git secret scanning & rotation (`R-01`), parameterized SQL (`R-02` / `F-03`), admin access lockdown + MFA (`R-03`), server-side IDOR ownership checks (`R-04` / `F-02`), and Mobile API ownership/field minimization (`R-05`).
- **Next Quarter — Waves 2–4 (`SEC-06`–`SEC-16`, `15.5 dev-days`, late Jan – Mar 2027):** Backend RBAC middleware, log PII redaction, staging/prod secret separation, login rate limiting (`F-01`), password-reset/cookie hardening, XSS/CSP headers, API rate limits, `main` branch protection, lightweight alerts, and structured JSON audit logs.

### Two Formal Trade-Offs Accepted *(Why Not Fix Everything Today?)*
- **`R-18` (`DL-001` — Staging-Only Scope):** We deliberately did **not** test live production during this first assessment to avoid risking downtime or exposing 40,000 real borrowers. Compensating controls: staging-vs-production config parity checklist + scheduled passive read-only production check after Wave 1 patches ship. **Review date: 31 March 2027.**
- **`R-17` (`CM-09` — Automated CI/DAST Pipeline Deferred 90 Days):** Setting up automated injection scanners before fixing known Tier 1–2 holes wastes scarce developer time. Compensating controls: mandatory 3-point PR security checklist + manual pre-release smoke tests. **Review date: 07 April 2027.**

### Decisions Requested from the Board

| # | Decision Needed | Plain-Language Rationale | Recommended Owner | Approve By |
| :---: | :--- | :--- | :--- | :---: |
| **1** | **Approve Sprint 1 Security Allocation (`9.5 dev-days`)** | Funds `SEC-01`–`SEC-05` to eliminate mass-breach and loan-fraud exposure while keeping 75% of capacity on product features. | Board / Tech Lead | **08 January 2027** |
| **2** | **Endorse Five One-Page Security Policies (`policies/`)** | Makes MFA on admin accounts, zero secrets in Git, log PII redaction, PR reviews, and incident steps official company rules. | Board / Tech Lead | **15 January 2027** |
| **3** | **Ratify Formal Risk Acceptances (`R-17` & `R-18`)** | Formally records why automated CI scanning and production active testing are deferred, with mandatory review dates (**31 Mar / 07 Apr 2027**). | Board Representative | **15 January 2027** |
| **4** | **Approve Post-Remediation Passive Production Check** | Authorizes read-only TLS, security-header, and log verification against production once Wave 1 fixes pass staging re-tests. | Tech Lead / Ops Lead | **20 March 2027** |
| **5** | **Evaluate Cyber-Liability Insurance *(Optional Transfer)*** | As a microfinance lender holding 40,000 borrowers' financial data, consider transferring residual breach-response costs once baseline controls close. | CFO / Board | **31 March 2027** |

### Bottom Line for Leadership
Completing Wave 1 in January 2027 removes the platform's most dangerous breach paths (**secret leaks, SQL injection, admin takeover, IDOR, and Mobile API over-exposure**) without halting product releases or hiring a full security team. Every supporting artefact—control matrix, attacker-gain risk register, synthetic lab evidence, policies, backlog, and decision log—is linked in the handover site (`index.html`) and [`README.md`](../README.md).

---

*Document History: `v1.0` — 29 December 2026 — Final two-page board-level executive summary prepared by Md Ashikur Rahman.*
