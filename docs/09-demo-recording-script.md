# 09 — Demo Recording Script *(2:30 – 2:50 Walkthrough)*

Use this script with **OBS Studio** or **Loom (free)** to record your 2–3 minute handover walkthrough. Share your screen showing either the live **GitHub Pages site** (`index.html`) or your local browser opening `index.html` from the repository folder.

---

| Time | What to Show on Screen | What to Say (~360 words total) |
| :---: | :--- | :--- |
| **0:00 – 0:25** | Open `index.html` (top hero + quick stats strip + navigation bar). | *"Hi, I'm Md Ashikur Rahman. This is my handover site for the Microfinance Lending Platform GRC Audit Readiness Package — Ezitech case study CS-501. It prepares a fictional lender serving 40,000 borrowers and run by four developers for a first-ever security audit, using 100% synthetic lab data and zero live production testing."* |
| **0:25 – 0:55** | Scroll through the **Two-Page Board Summary** section at the top of `index.html`. | *"At the top is a plain-language, two-page board summary. It shows three headline numbers: 18 controls mapped with 8 missing, 18 risks ranked by real attacker gain, and three reproducible lab findings. It also lists five clear decisions the board needs to approve—starting with 9.5 developer-days for Sprint 1 by January 8th."* |
| **0:55 – 1:25** | Click **Scope & Auth** (`01-scope-and-authorisation.md`), then **Control Matrix** (`04-control-mapping-matrix.md`), then **Risk Register** (`05-risk-register.md`). | *"Every deliverable is linked directly from the navigation bar. Our scope and authorisation statement is dated before testing and locks everything to an isolated staging copy. The control matrix maps 18 ISO 27001 Annex A and NIST CSF 2.0 controls across all six modules. From those gaps, the risk register sorts every risk by what an attacker actually gains—putting leaked secrets, SQL injection, admin access, IDOR, and Mobile API BOLA ahead of scanner noise—and formally accepts two bounded risks, R-17 and R-18, with written justifications and review dates."* |
| **1:25 – 1:55** | Click **Findings Register** (`06-findings-register.md`) and briefly open one `.txt` file under `evidence/`. | *"Next is the evidence pack under `evidence/`. Seven text files capture synthetic local-lab HTTP requests, responses, and logs proving three core findings: unthrottled brute-force logins (F-01), horizontal IDOR across synthetic borrower records (F-02), and SQL injection login bypass (F-03). Each links straight back to its control, risk, and reproducible `curl` steps."* |
| **1:55 – 2:25** | Click **Policies** (`policies/`) and **Developer Backlog** (`07-developer-backlog.md`). | *"To keep things workable for four developers, I wrote five one-page, plain-language policies covering access control, secrets, logging, secure SDLC, and incident response. Then I turned all 16 open risks into prioritized tickets capped at 9.5 dev-days this sprint—under 25% of team capacity—with the remaining 11 queued for next quarter."* |
| **2:25 – 2:45** | Click **Decision Log** (`03-decision-log.md`) and return to `index.html` footer / `README.md`. | *"Finally, the decision log records every major trade-off across the project—from staging-only testing to sprint capping and zero-build GitHub Pages hosting—and the README gives any stranger step-by-step instructions to navigate or reproduce the package. Thanks for watching!"* |

---

### After Recording
1. Upload the video to Loom or YouTube (Unlisted), or save the MP4.
2. Replace `https://your-demo-link-here` in `README.md` and `index.html` with your live recording URL.
3. Commit and push to GitHub so GitHub Pages updates automatically.
