# Secure-help-desk — Commit history log

**Repository:** https://github.com/Prithvi-P-Patil/Secure-help-desk  
**Branch:** `main`  
**Author:** Prithvi Patil  

For the full sync checklist and file inventory, see [commit-report.md](commit-report.md).

---

## Commits on GitHub (chronological)

### 001 — `8c6d49a` — Mon 23 Nov 2026 14:44 UTC
**Initial commit**  
Added: `README.md`, `.gitignore`  
Status: repo shell only.

### 002 — `f5818d0` — Mon 23 Nov 2026 22:06 UTC
**Set up Flask project with home page**  
Added: `app.py`, `requirements.txt`, Day 1 `progress-log.md`, `.DS_Store` ignore  
Status: Day 1 hello app live.

### 003 — `23f56c3` — Wed 25 Nov 2026 18:47 UTC
**Update Day 1 progress log with security decisions and fixes**  
Changed: progress log (hygiene notes; Day 2 heading)  
Status: docs only.

### 004 — `17b868a` — Sun 29 Nov 2026 20:19 UTC
**Add Day 2 and Day 3 progress log: Flask learning and security tests**  
Changed: progress log (factory/SQLite/auth/security tests described)  
Status: narrative only — Flaskr code was still local.

### 005 — `8575d16` — Sun 29 Nov 2026 20:25 UTC
**Fix Day 3 date and added new details in progress log**  
Changed: Day 3 date + 403 / login-redirect test notes  
Status: docs only.

### 006 — `1fb29cf` — Thu 3 Dec 2026 (local; push if needed)
**Add Flaskr practice app and align Days 2–3 with GitHub**  
Added: full `flaskr/` package from local `flask-practice`  
Updated: `README.md`, this log, `docs/commit-report.md`  
Status: Days 1–3 practice code aligned.

### 007 — `ff223a5` — Thu 3 Dec 2026
**Add helpdesk app with user tickets and admin controls**  
Added: `helpdesk/` (auth, tickets, admin users), `docs/helpdesk-plan.md`  
Updated: `app.py` entry point, `README.md`, this log, progress log  
Status: Users create/edit/delete own tickets; admin views all, sets Open/Closed, manages users. Seed admin: `admin` / `admin`.

### 008 — `74a73e5` — Fri 4 Dec 2026
**Add functional and security test evidence**  
Added: `docs/evidence/` (pass table + key screenshots)  
Status: Ownership 403, XSS escape, admin flows, and login redirect recorded.

### 009 — `1767d45` — Fri 4 Dec 2026
**Document security features and polish project README**  
Added: `docs/security-features.md`  
Updated: `README.md` (features, roles, security table)  
Status: README suitable for GitHub demo / CA appendix.

### 010 — `aa00dbf` — Fri 4 Dec 2026
**Record testing completion in progress and commit logs**  
Updated: `docs/progress-log.md`, this log  
Status: Helpdesk MVP marked demonstrable for coursework.

### 011 — (today) — Fri 4 Dec 2026
**Add Bandit SAST reports and screenshots**  
Added: `docs/sast/` (txt/html/json reports + evidence screenshots)  
Updated: `README.md` SAST section  
Status: Checklist item 25 — SAST completed with Bandit.

---

## Current tree

```
app.py                 → boots helpdesk
helpdesk/              → main Secure Helpdesk app
flaskr/                → Days 2–3 practice (kept)
requirements.txt
docs/progress-log.md
docs/commit-report.md
docs/commit-history-log.md
docs/helpdesk-plan.md
docs/security-features.md
docs/evidence/         → functional test screenshots + results
docs/sast/             → Bandit SAST reports + screenshots
```

*Updated 4 December 2026 after SAST commit.*
