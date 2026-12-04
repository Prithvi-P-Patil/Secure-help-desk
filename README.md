# Secure Helpdesk Ticketing System

Flask helpdesk for coursework: users raise tickets; admins manage status and accounts.

## Features

- Register / login / logout with hashed passwords and sessions
- Users create, view, edit, and delete **their own** tickets
- Admins see **all** tickets, set status **Open** or **Closed**, delete any ticket
- Admins manage roles at `/admin/users`
- Jinja auto-escaping (XSS), SQL placeholders, ownership **403**, `login_required`

## Layout

```
Secure-help-desk/
├── app.py              # entry: helpdesk.create_app()
├── helpdesk/           # main app (auth, tickets, admin)
├── flaskr/             # earlier practice app (kept for coursework)
├── docs/               # logs, plan, test evidence
├── requirements.txt
└── instance/           # local SQLite (gitignored)
```

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
flask --app app init-db
```

`init-db` creates tables and seed admin: **admin / admin**

## Run

```bash
flask --app app run --port 5001
```

Open http://127.0.0.1:5001/

## Security (three checks documented)

| Control | How we tested | Evidence |
|--------|----------------|----------|
| Ownership | Other user opens `/<id>/update` → **403** | `docs/evidence/27-bob-403-edit-others-ticket.png` |
| XSS | Ticket body `<script>…</script>` shows as text | `docs/evidence/23-xss-escaped-as-text.png` |
| Login required | Logged out `/create` → redirect to login | `docs/evidence/31-logout-create-redirects-login.png` |

Full pass list: [docs/evidence/helpdesk-test-results-2026-12-04.md](docs/evidence/helpdesk-test-results-2026-12-04.md)

## SAST

Bandit scan of `helpdesk/` (4 Dec 2026): 1 Low finding (`SECRET_KEY='dev'`).  
Reports and screenshots: [docs/sast/](docs/sast/README.md)

## Docs

- [Progress log](docs/progress-log.md)
- [Commit history](docs/commit-history-log.md)
- [Helpdesk plan](docs/helpdesk-plan.md)
- [Test evidence](docs/evidence/README.md)
- [SAST (Bandit)](docs/sast/README.md)
