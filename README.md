# Secure-help-desk

Secure Web Development project – Helpdesk Ticket System.

This repo now includes the full early coursework stack:

1. **Day 1** – minimal Flask hello app (`app.py`)
2. **Days 2–3** – Flaskr practice app (`flaskr/`) covering app factory, SQLite, auth, sessions, ownership checks, and XSS/SQLi-safe patterns
3. **Next** – evolve into the helpdesk ticket system on top of these secure Flask foundations

## Project layout

```
Secure-help-desk/
├── app.py                 # Day 1 minimal home page
├── flaskr/                # Day 2–3 Flaskr practice application
│   ├── __init__.py        # application factory
│   ├── db.py / schema.sql # SQLite + instance DB
│   ├── auth.py            # register/login, hashing, sessions, login_required
│   ├── blog.py            # posts + ownership (403) checks
│   ├── templates/         # Jinja auto-escaping (XSS defence)
│   └── static/
├── requirements.txt
└── docs/
    ├── progress-log.md
    └── commit-report.md
```

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Run Day 1 hello app

```bash
flask --app app run --port 5001
```

Open http://127.0.0.1:5001/

## Run Flaskr (Days 2–3)

```bash
flask --app flaskr init-db
flask --app flaskr run --port 5001
```

Open http://127.0.0.1:5001/

- Register / log in under `/auth`
- Create posts (login required)
- Only the author sees Edit; other users get **403** if they force `/<id>/update`

`instance/` and `.venv/` stay local (gitignored).

## Security patterns already in Flaskr

| Control | Where |
|--------|--------|
| Password hashing | `flaskr/auth.py` (`generate_password_hash` / `check_password_hash`) |
| SQL placeholders | `auth.py`, `blog.py` (`?` binds) |
| Sessions + `login_required` | `auth.py`; used on create/update/delete |
| Ownership → 403 | `blog.get_post()` |
| XSS auto-escape | Jinja `{{ ... }}` in templates |
| Defence in depth (UI) | Edit link only for post author |

## Docs

- [Progress log](docs/progress-log.md)
- [Commit report](docs/commit-report.md)
