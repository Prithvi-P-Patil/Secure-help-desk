# Three major security features

## 1. Ticket ownership (403)

Only the ticket creator (or an admin) may edit or delete a ticket.  
`helpdesk/tickets.py` → `get_ticket()` compares `created_by` to `g.user['id']` and calls `abort(403)` for other users.

**Test:** log in as bob, open another user’s `/<id>/update` URL.  
**Result:** Forbidden. Screenshot: `evidence/27-bob-403-edit-others-ticket.png`

## 2. XSS defence (auto-escape)

Ticket subject and description are rendered with Jinja `{{ ... }}`, which escapes HTML by default.

**Test:** create a ticket whose body is `<script>alert('XSS')</script>`.  
**Result:** text is shown; no alert runs. Screenshot: `evidence/23-xss-escaped-as-text.png`

## 3. Login required for ticket actions

Create / update / delete routes use `@login_required`. Guests are sent to `/auth/login`.

**Test:** log out, visit `/create`.  
**Result:** redirect to login. Screenshot: `evidence/31-logout-create-redirects-login.png`

## Also in place

- Password hashing (`generate_password_hash` / `check_password_hash`)
- SQL placeholders (`?`) on all queries
- Admin-only routes via `@admin_required` (manage users, status changes)
