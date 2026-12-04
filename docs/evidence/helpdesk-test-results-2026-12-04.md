# Helpdesk functional / security test results — 4 Dec 2026

Automated browser + Flask test-client checks against http://127.0.0.1:5001/

| # | Test | Result | Screenshot |
|---|------|--------|------------|
| 1 | Welcome (logged out) | Pass | `17-helpdesk-welcome.png` |
| 2 | Register page | Pass | `18-register-page.png` |
| 3 | Register user `carol` | Pass | `19-register-carol-filled.png` |
| 4 | Login page | Pass | `20-login-page.png` |
| 5 | Carol logged in (own tickets only) | Pass | `21-carol-logged-in.png` |
| 6 | Create ticket | Pass | `22-carol-create-ticket.png` |
| 7 | XSS stored as text (not executed) | Pass | `23-xss-escaped-as-text.png` |
| 8 | Edit own ticket | Pass | `24-carol-edit-own-ticket.png` |
| 9 | Wrong password flash | Pass | `25-login-incorrect-password.png` |
| 10 | Bob cannot see others' tickets | Pass | `26-bob-cannot-see-others-tickets.png` |
| 11 | Bob force `/4/update` → 403 | Pass | `27-bob-403-edit-others-ticket.png` |
| 12 | Admin sees all tickets | Pass | `28-admin-sees-all-tickets.png` |
| 13 | Admin manage users | Pass | `29-admin-manage-users.png` |
| 14 | Admin status Open/Closed only | Pass | `30-admin-status-open-closed.png` |
| 15 | Logged out `/create` → login | Pass | `31-logout-create-redirects-login.png` |

Also verified via Flask test client: bob 403, admin close ticket, admin users page, logout→create redirect.

Note: test passwords for alice/bob/admin were reset to `secret` during automation (carol remains `secret` from register).
