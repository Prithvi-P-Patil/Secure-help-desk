# Secure Helpdesk Ticketing System

Register/login helpdesk with user tickets and admin controls.

## Layout

```
Secure-help-desk/
├── app.py
├── helpdesk/       # main app
├── flaskr/         # practice (coursework)
├── docs/
├── requirements.txt
└── instance/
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

## Roles

| Role | Can do |
|------|--------|
| **User** | Register, log in, create tickets, view/edit/delete **own** tickets |
| **Admin** | View all tickets, change status, delete any ticket, manage users at `/admin/users` |

## Docs

- [Progress log](docs/progress-log.md)
- [Commit report](docs/commit-report.md)
- [Helpdesk plan](docs/helpdesk-plan.md)
