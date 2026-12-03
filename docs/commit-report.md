# Commit report — full project sync

**Repo:** https://github.com/Prithvi-P-Patil/Secure-help-desk  
**Prepared:** 3 December 2026  
**Purpose:** Align local Flaskr practice code with GitHub so Days 1–3 match what the progress log describes.

---

## 1. Previous GitHub history (already on `main`)

| Commit | Date (UTC) | What landed on GitHub | Gap |
|--------|------------|------------------------|-----|
| `8c6d49a` | 23 Nov 14:44 | README + `.gitignore` | No app |
| `f5818d0` | 23 Nov 22:06 | `app.py`, `requirements.txt`, Day 1 log | Day 1 only |
| `23f56c3` | 25 Nov 18:47 | Day 1 security notes in progress log | Docs only |
| `17b868a` | 29 Nov 20:19 | Day 2–3 progress log text | **Flaskr code missing** |
| `8575d16` | 29 Nov 20:25 | Day 3 date + test detail | **Flaskr code missing** |

Those last two commits *described* Flaskr (factory, SQLite, hashing, placeholders, sessions, ownership, XSS tests) but the code lived only in a local `flask-practice/` folder.

---

## 2. This sync — what is being committed now

### Added — `flaskr/` (from local flask-practice)

| File | Role | Aligns to |
|------|------|-----------|
| `flaskr/__init__.py` | `create_app()`, instance config, blueprints | Day 2 |
| `flaskr/db.py` | SQLite connect, `init-db` CLI | Day 2 |
| `flaskr/schema.sql` | `user` + `post` tables | Day 2 |
| `flaskr/auth.py` | Hashing, sessions, `login_required`, placeholders | Day 3 |
| `flaskr/blog.py` | CRUD, ownership `abort(403)`, placeholders | Day 3 |
| `flaskr/templates/**` | Auto-escape; owner-only Edit link | Day 3 |
| `flaskr/static/style.css` | UI styling | Days 2–3 |

### Updated

| File | Change |
|------|--------|
| `README.md` | Full layout, setup, run commands, security table |
| `docs/commit-report.md` | This report |
| `docs/commit-history-log.md` | Points at aligned full project state |

### Unchanged (still valid)

| File | Notes |
|------|--------|
| `app.py` | Day 1 hello app kept |
| `requirements.txt` | Flask 3.1.3 stack still correct for Flaskr |
| `docs/progress-log.md` | Day 1–3 narrative unchanged |
| `.gitignore` | Already ignores `.venv/`, `instance/`, `__pycache__` |

### Not committed (correctly excluded)

- `.venv/`
- `instance/flaskr.sqlite` (local DB)
- `__pycache__/`

---

## 3. Claim → code checklist (after this commit)

| Progress-log claim | Satisfied by |
|--------------------|--------------|
| Flask home / requirements | `app.py`, `requirements.txt` |
| App factory + instance + SQLite | `flaskr/__init__.py`, `db.py`, `schema.sql` |
| Password hashing | `auth.py` |
| SQL placeholders (SQLi defence) | `auth.py`, `blog.py` |
| Sessions + `login_required` | `auth.py` + blog routes |
| Templates + auto-escaping (XSS) | Jinja templates |
| Ownership → 403 | `blog.get_post()` |
| Edit hidden for non-owner | `templates/blog/index.html` |
| Logged-out `/create` → login | `@login_required` on `create` |
| Helpdesk tickets | **Not yet** — next project phase |

---

## 4. Suggested commit message

```
Add Flaskr practice app and align Days 2–3 with GitHub

Bring in the local flask-practice package so the progress log
matches real code: app factory, SQLite, auth, ownership, and
XSS/SQLi-safe patterns. Update README and commit report.
```

---

## 5. Post-commit verify

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
flask --app flaskr init-db
flask --app flaskr run --port 5001
```

Manual checks (same as Day 3 log):

1. Register Alice, create a post; register Bob → Bob has no Edit; `/<id>/update` as Bob → **403**
2. Post body with `<script>…</script>` → rendered as text, not executed
3. Log out → open `/create` → redirect to login

---

*Report for the full-project alignment commit.*
