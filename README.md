# Microfinance Lending Platform Security Assessment — GRC Audit Readiness Package

**Standard Alignment:** ISO/IEC 27001:2022 & NIST CSF 2.0  
**Client / Case Study:** Ezitech (Industry Case Study CS-501 — Fictional Microfinance Lender)  
**Assessor (Intern):** Md Ashikur Rahman  
**Document Date:** 29 December 2026  
**Assessment Window:** 13 December 2026 – 07 January 2027 *(25 days)*  
**Current Milestone:** **Task 6 — Final Handover Package (6 of 6 Tasks Completed)**

- **Live Handover Site (GitHub Pages):** Open [`index.html`](index.html) locally, or enable **Settings → Pages → Deploy from branch (`main`, `/ (root)`)** on GitHub (`.nojekyll` is already included).
- **2–3 Minute Demo Recording:** *(Insert your Loom / YouTube Unlisted link after recording using [`docs/09-demo-recording-script.md`](docs/09-demo-recording-script.md): `https://your-demo-link-here`)*

---

## Stranger's Quick Guide — What Every Deliverable Does

This repository prepares a **fictional microfinance lender** (40,000 borrowers, web platform + Android app, **4 developers and no dedicated security specialist**) for its first-ever security audit using **100% synthetic sample data** and **local-lab simulations only**.

| Order | Deliverable | Purpose (Plain Language) |
| :---: | :--- | :--- |
| **Start** | **[`index.html`](index.html)** | Single-page GitHub Pages handover portal with navigation, board summary at the top, and links to every file. |
| **Exec** | **[`docs/08-board-executive-summary.md`](docs/08-board-executive-summary.md)** | Two-page plain-language brief for the board: what we found, borrower impact, 5 decisions requested, and approval dates. |
| **1** | **[`docs/01-scope-and-authorisation.md`](docs/01-scope-and-authorisation.md)** | Dated pre-testing scope (`20 Dec 2026`), Rules of Engagement, staging-only rule, and own-lab declaration. |
| **2** | **[`docs/02-test-plan.md`](docs/02-test-plan.md)** | Non-destructive test matrix (`TP-01`–`TP-09`) covering all six core modules (`MOD-01`–`MOD-06`). |
| **3** | **[`docs/03-decision-log.md`](docs/03-decision-log.md)** | Project trade-offs (`DL-001` staging vs. prod, `DL-002` attacker-gain ranking & acceptances, `DL-003` 25% sprint cap, `DL-004` zero-build site). |
| **4** | **[`docs/04-control-mapping-matrix.md`](docs/04-control-mapping-matrix.md)** | Maps 18 high-impact ISO/IEC 27001:2022 Annex A & NIST CSF 2.0 controls (`1 Present / 9 Partial / 8 Missing`). |
| **5** | **[`docs/05-risk-register.md`](docs/05-risk-register.md)** *(+ [`.csv`](docs/05-risk-register.csv))* | Ranks 18 risks by real attacker gain (not scanner scores) with two formally accepted risks (`R-17`, `R-18`) and review dates. |
| **6** | **[`docs/06-findings-register.md`](docs/06-findings-register.md)** *(+ [`.csv`](docs/06-findings-register.csv))* & **[`evidence/`](evidence/)** | Proves `F-01` (brute force), `F-02` (IDOR), and `F-03` (SQLi) with 7 synthetic lab-format `.txt` HTTP captures and logs + `curl` reproduction steps. |
| **7** | **[`policies/`](policies/)** | Five one-page plain-language policies: Access Control, Secrets Management, Logging & Monitoring, Secure SDLC, and Incident Response. |
| **8** | **[`docs/07-developer-backlog.md`](docs/07-developer-backlog.md)** *(+ [`.csv`](docs/07-developer-backlog.csv))* | 16 prioritized engineering tickets (`SEC-01`–`SEC-16`): **9.5 dev-days This Sprint** (24% capacity) and **15.5 dev-days Next Quarter**. |
| **Demo** | **[`docs/09-demo-recording-script.md`](docs/09-demo-recording-script.md)** | Timed 2:45 walkthrough script ready for OBS Studio or Loom. |

---

## How Developers Work the Backlog & Maintain Policies

- **Picking up a ticket:** Pull the highest-priority `SEC-XX` ticket assigned to your role from `This Sprint` in `docs/07-developer-backlog.md`. Put `SEC-XX / CM-XX / R-XX` in your PR title, satisfy all acceptance criteria, verify via the linked `TP-XX` test on staging/local lab (synthetic data only), pass the 3-point PR check in `policies/04-secure-sdlc-policy.md`, and attach redacted verification output under `evidence/<module-id>/`.
- **Maintaining policies:** Each policy in `policies/` stays one page or less, names an owner, and is reviewed **every 6 months** (or after any incident/role change). Changes happen via PR; temporary exceptions go in `docs/03-decision-log.md` with a review date.

## How to Reproduce the Three Lab Findings (`F-01`–`F-03`)

Run strictly against your own local **OWASP Juice Shop** (`docker run --rm -p 3000:3000 bkimminich/juice-shop`) or free **PortSwigger Web Security Academy** labs using synthetic accounts:

1. **`F-01` (`CM-01` / `R-09` → `SEC-09`):** Send 6 rapid wrong-password logins to `POST /rest/user/login` for `borrower_a@lab.local`; confirm all return `HTTP 401` with no `429`/lockout.
2. **`F-02` (`CM-04` / `R-04` → `SEC-04`):** Replay synthetic `borrower_a`'s token against `borrower_b`'s loan/record ID and confirm `HTTP 200 OK` instead of `403`/`404`.
3. **`F-03` (`CM-07` / `R-02` → `SEC-02`):** Send `{"email":"'","password":"x"}` to observe `SQLITE_ERROR`, then `{"email":"admin@lab.local'--","password":"invalid_password"}` to observe the auth-bypass `HTTP 200` token.

Exact `curl` and `grep`/`awk` commands live in **[`docs/06-findings-register.md`](docs/06-findings-register.md)**.

---

## Publishing on GitHub Pages

1. Push this repository to GitHub (`main` branch).
2. Open **Settings → Pages → Build and deployment**.
3. Under **Source**, choose **Deploy from a branch** → Branch: `main`, Folder: `/ (root)` → **Save**.
4. GitHub Pages serves `index.html` cleanly (`.nojekyll` disables Jekyll processing).

---

## Repository Structure

```text
.
├── .nojekyll
├── index.html                          # GitHub Pages handover site
├── README.md                           # Stranger-friendly navigation guide
├── docs/
│   ├── 01-scope-and-authorisation.md
│   ├── 02-test-plan.md
│   ├── 03-decision-log.md              # DL-001 through DL-004
│   ├── 04-control-mapping-matrix.md
│   ├── 05-risk-register.md
│   ├── 05-risk-register.csv
│   ├── 06-findings-register.md
│   ├── 06-findings-register.csv
│   ├── 07-developer-backlog.md
│   ├── 07-developer-backlog.csv
│   ├── 08-board-executive-summary.md   # 2-page executive brief
│   └── 09-demo-recording-script.md     # 2–3 min walkthrough script
├── evidence/
│   ├── MOD-01/
│   │   ├── TP-01_brute-force_http_capture.txt
│   │   └── TP-01_brute-force_auth_log.txt
│   ├── MOD-02/
│   │   ├── TP-03_idor-horizontal_http_capture.txt
│   │   └── TP-03_idor-horizontal_access_log.txt
│   ├── MOD-03/
│   │   ├── TP-05_sqli-login_http_capture.txt
│   │   └── TP-05_sqli-login_app_log.txt
│   └── MOD-05/
│       └── TP-08_combined-audit-log_excerpt.txt
└── policies/
    ├── 01-access-control-policy.md
    ├── 02-secrets-management-policy.md
    ├── 03-logging-and-monitoring-policy.md
    ├── 04-secure-sdlc-policy.md
    └── 05-incident-response-policy.md
```

---

## Roadmap (6-Task GRC Package — Complete)

| # | Task | Duration | Status |
| :---: | :--- | :---: | :--- |
| 1 | Scope, authorisation and test plan for the fictional lender's staging copy | 3 days | Completed |
| 2 | Control mapping matrix: ISO 27001 Annex A and NIST CSF to the six modules | 4 days | Completed |
| 3 | Risk register ranked by attacker gain, with treatment decisions | 4 days | Completed |
| 4 | Evidence pack: sample logs, request/response captures and findings register | 5 days | Completed |
| 5 | Policy set and developer action backlog the four-person team can work through | 5 days | Completed |
| **6** | **Board summary, handover site and demo recording** | **4 days** | **Completed (Ready for Review)** |
