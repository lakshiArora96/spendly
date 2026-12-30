# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Spendly is a Flask + SQLite personal expense tracker (amounts in ₹). It is a step-by-step course project: the codebase is a starter skeleton that students fill in one numbered step at a time.

## Commands

Run from this directory (the git root). The virtualenv is one level up, outside the repo.

```powershell
..\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py                                        # dev server, debug on, http://localhost:5001

python -m pytest                                     # all tests
python -m pytest tests/test_auth.py::test_name       # single test (path is an example)
```

There are no tests yet, and no linter or build step is configured. `pytest-flask` is installed; its `client` fixture needs an `app` fixture, which would go in a `conftest.py`.

## Architecture

- `app.py` holds every route in a single module, with no blueprints or app factory. It does not import `database/` yet.
- Unbuilt features exist as placeholder routes returning "coming in Step N": logout (3), profile (4), add/edit/delete expense (7–9). Implement only the step being asked for and leave the other placeholders alone.
- `database/db.py` contains only the Step 1 spec. It should provide `get_db()` (SQLite connection with `row_factory` set and foreign keys enabled), `init_db()` (`CREATE TABLE IF NOT EXISTS`) and `seed_db()` (development sample data). The database file is `expense_tracker.db`, which is gitignored.
- The login and register templates already POST to `/login` and `/register` and render an `error` variable, but both routes accept only GET, so submitting returns 405.

## Front end

- Templates extend `templates/base.html`, which provides the navbar, footer and the `title`, `head`, `content` and `scripts` blocks.
- `static/css/style.css` is global; its `:root` variables define the palette, fonts and radii, so use them for new styles.
- Page-specific CSS goes in its own file linked from the `head` block. `static/css/landing.css` does this for the landing hero and video modal, with `lp-` prefixed classes and sizes expressed as multiples of `--u`.
- JavaScript is plain, with no framework or bundler. `static/js/main.js` loads on every page; the landing modal script is inline in that template's `scripts` block.
