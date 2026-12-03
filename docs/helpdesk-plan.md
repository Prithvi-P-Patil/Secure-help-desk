# Helpdesk Ticketing System – Basic Plan

**Goal:** Turn the Flaskr foundation (auth, SQLite, sessions, ownership) into a Secure Helpdesk app.  
**Deadline context:** CA due 7 Dec 2026 — keep the first version small and demonstrable.

---

## 1. What the app should do (MVP)

| Who | Can do |
|-----|--------|
| **User** | Register/login, create tickets, view own tickets, add comments on own tickets |
| **Support Agent** | View assigned tickets, update status, add comments |
| **Admin** | View all tickets, assign tickets to agents, change status, manage roles |

Statuses: **Open → In Progress → Resolved → Closed**  
Priorities: **Low / Medium / High**

---

## 2. Database design (step 16)

Reuse Flaskr’s `user` idea, then add helpdesk tables.

### `user`
| Column | Type | Notes |
|--------|------|--------|
| id | INTEGER PK | auto |
| username | TEXT UNIQUE | required |
| password | TEXT | hashed |
| role | TEXT | `user` / `agent` / `admin` (default `user`) |

### `ticket`
| Column | Type | Notes |
|--------|------|--------|
| id | INTEGER PK | auto |
| created_by | INTEGER FK → user.id | ticket owner |
| assigned_to | INTEGER FK → user.id | nullable until assigned |
| subject | TEXT | required |
| description | TEXT | required |
| priority | TEXT | Low / Medium / High |
| status | TEXT | Open / In Progress / Resolved / Closed |
| created | TIMESTAMP | default now |
| updated | TIMESTAMP | default now |

### `comment`
| Column | Type | Notes |
|--------|------|--------|
| id | INTEGER PK | auto |
| ticket_id | INTEGER FK → ticket.id | |
| author_id | INTEGER FK → user.id | |
| body | TEXT | required |
| created | TIMESTAMP | default now |

### `ticket_history`
| Column | Type | Notes |
|--------|------|--------|
| id | INTEGER PK | auto |
| ticket_id | INTEGER FK → ticket.id | |
| changed_by | INTEGER FK → user.id | |
| field_name | TEXT | e.g. status, assigned_to, priority |
| old_value | TEXT | |
| new_value | TEXT | |
| created | TIMESTAMP | default now |

### How they connect

```
user ──creates──► ticket
user ──assigned──► ticket (agent)
ticket ◄── comment (many)
ticket ◄── ticket_history (many)
```

---

## 3. Security rules (carry over from Flaskr)

- Password hashing + sessions + `login_required`
- SQL placeholders (`?`) only — never string-build queries
- Jinja auto-escape for subject/description/comments (XSS)
- Ownership: normal users only see/edit **their** tickets
- Role checks: agent/admin actions blocked for normal users (server-side, not only hide buttons)
- Validate priority/status against allowed lists

---

## 4. Build order (after this plan)

1. **Schema** — new `schema.sql` (or extend) + `init-db`
2. **Roles on user** — add `role`; seed one admin for demos
3. **Create ticket** — form + insert (status = Open)
4. **List / view tickets** — user sees own; agent/admin see relevant set
5. **Update / delete (or cancel)** — owner or admin; log changes in `ticket_history`
6. **Assignment** — admin sets `assigned_to`
7. **Status management** — agent/admin move through Open → … → Closed
8. **Comments** — on ticket detail page
9. **Polish security + README** — then testing / report / video

---

## 5. Suggested app shape (keep simple)

Option A (fastest for CA): replace blog routes with ticket routes inside `flaskr/` (rename blueprints later if needed).  
Option B: new package `helpdesk/` beside Flaskr — more files, more time.

**Recommendation for the deadline:** Option A — reuse auth/db, swap blog → tickets.

*Note: live entry is now `helpdesk/` via `app.py`; Flaskr stays as coursework practice.*

---

## 6. Demo accounts (for video / testing)

| Username | Role | Purpose |
|----------|------|---------|
| alice | user | create tickets |
| bob | agent | work assigned tickets |
| admin | admin | assign + oversee |

---

## Next action

When you approve this plan, mark checklist **16** done, then start **17** (ticket creation) on top of the existing Flask app.
