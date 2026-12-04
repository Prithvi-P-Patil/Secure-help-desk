## Day 1 – Monday 23 November 2026

### What I did
- installed Vs code and python and Flask app on GitHub

### Problems I faced and how I fixed them
- port 5000 taken by airplay, used 5001
Copilot off · .DS_Store ignored · "Don't Allow" local network · debug mode only for local development · token instead of password
### Security decisions I made (and why)
-

### What I learned
- I ran pip freeze > requirements.txt, pip looked inside the venv and wrote down everything installed: Flask, plus the libraries Flask depends on (Werkzeug, Jinja2, Click and others), each with a version number like flask==3.1.3.

Why it matters:

the venv folder is not uploaded to GitHub (it's in .gitignore), so anyone downloading the project has no libraries.
They create their own venv and run pip install -r requirements.txt. pip reads the list and installs the exact same versions you used.

- 200 means "OK, success": the server found the page and sent it back.

## Day 2 - Wednesday 25 November 2026

### What I did
I learnt more about the project and application factory, instance folder, SQLite database

### What I learned
I learned more on SQLite as it is a new sector for me

## Day 3 - Sunday 29 November 2026

### What I learned
I learnt more on password hashing , did a test coding (Flaskr),placeholders (SQL injection), sessions, login_required, templates + auto-escaping, ownership checks

### Problems occured and i fixed 
- I had forgot to write in the create funtion which lead to the page not loading properly, had errors.
- Tested the test code and verified 3 things
 1. Once a user logs in and creates a note , a different user can only view it and not edit it.(typed the URL /2/update as Bob and got 403 Forbidden, which is the server-side check (it shows defence in depth more clearly)
 2. XSS is not alowed , the code does not execute any scripts provided by the user.
 3. login-redirect test - User was logged out then I directly put in the create URL , the page redirected to the login page.
- Defence in depth was implied by not showing the edit button to the new logged in user.

## Project sync – Wednesday 3 December 2026

### What I did
- Brought the local Flaskr practice app (`flaskr/`) into this GitHub repo so Days 2–3 match the progress log
- Updated README with setup/run steps and security checklist
- Kept Day 1 `app.py` as the original hello app

## Helpdesk MVP – Thursday 3 December 2026

### What I did
- Built `helpdesk/` as the main app: register/login, tickets, admin user management
- Pointed `app.py` at `helpdesk.create_app()`
- Users: create / view / edit / delete **own** tickets only
- Admin: view all tickets, set status **Open** or **Closed**, delete any ticket, manage roles at `/admin/users`
- Seeded admin account on `init-db` (`admin` / `admin`)
- Kept `flaskr/` and docs for coursework evidence

## Testing and docs – Friday 4 December 2026

### What I did
- Ran full functional/security checks (register, tickets, ownership 403, XSS, admin, login redirect)
- Stored evidence under `docs/evidence/` with a pass table and screenshots
- Documented three major security features in `docs/security-features.md`
- Updated README with features, roles, and security evidence links

### Result
Helpdesk MVP is demonstrable: user ticket CRUD, admin controls, and the three security checks are recorded for the CA.

## SAST – Friday 4 December 2026

### What I did
- Ran Bandit on `helpdesk/`
- Saved txt/html/json reports and screenshots in `docs/sast/`
- One Low finding: hardcoded `SECRET_KEY='dev'` (accepted for local demo)

