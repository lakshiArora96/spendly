# Spec: Registration

## Overview
Make the existing sign-up form work. `templates/register.html` already POSTs to
`/register`, but the route accepts only GET, so submitting returns 405. This step
validates the submitted name, email and password, stores a new row in `users`
with a hashed password, and sends the visitor to the sign-in page. It is the
first feature to write user data through the Step 1 data layer, and login
(Step 3) depends on the accounts it creates.

## Depends on
- Step 1: Database setup (`users` table, `get_db()`, `init_db()`)

## Routes
No new routes. One existing route changes:
- `GET /register` — show the registration form — public
- `POST /register` — validate and create the account, then redirect to
  `/login?registered=1` — public

## Database changes
No database changes. The `users` table in `database/db.py` already has `name`,
`email` (`UNIQUE`), `password_hash` and `created_at`.

Add one function to `database/db.py`:
- `create_user(name, email, password)` — hashes the password, inserts the row,
  closes the connection and returns the new user id. A duplicate email raises
  `sqlite3.IntegrityError`.

## Templates
- **Create:** none
- **Modify:**
  - `templates/register.html` — form `action` uses `url_for('register')`; name
    and email keep their submitted values after an error; password inputs get
    `minlength="8"`
  - `templates/login.html` — show "Account created. Please sign in." when the
    `registered` query parameter is present

## Files to change
- `app.py` — accept GET and POST on `/register`; import `request`, `redirect`,
  `url_for`, `sqlite3` and `create_user`
- `database/db.py` — add `create_user()`
- `templates/register.html`
- `templates/login.html`
- `static/css/style.css` — add an `.auth-success` style next to `.auth-error`

## Files to create
None

## New dependencies
No new dependencies

## Rules for implementation
- No SQLAlchemy or ORMs
- Parameterised queries only
- Passwords hashed with werkzeug
- Use CSS variables — never hardcode hex values
- All templates extend `base.html`
- Validate on the server, not only with HTML attributes:
  - Strip whitespace from name and email; lowercase the email
  - All three fields are required
  - Email has text on both sides of an `@`
  - Password is at least 8 characters and is not stripped
- On a validation error, re-render `register.html` with the `error` variable and
  status 400
- Detect duplicate emails by catching `sqlite3.IntegrityError`, not by checking
  before inserting
- Never put the password back into the rendered page
- Do not log the user in or add sessions; that is Step 3
- Leave `POST /login` and the placeholder routes unchanged

## Definition of done
- [ ] `GET /register` shows the form
- [ ] Submitting valid details redirects to `/login?registered=1` and shows the
      success message
- [ ] The new row is in `users`, and `password_hash` is not the plain password
- [ ] Registering `demo@spendly.com` again, in any letter case, shows an
      "already registered" error and adds no row
- [ ] A password shorter than 8 characters is rejected by the server
- [ ] A name made only of spaces is rejected
- [ ] After an error, name and email are still filled in and password is empty
- [ ] Opening `/login` directly shows no success message
- [ ] The app restarts without errors and existing data is kept
