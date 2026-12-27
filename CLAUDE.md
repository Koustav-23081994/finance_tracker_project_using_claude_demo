# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Spendly: a server-rendered personal expense tracker (Flask + Jinja2 + SQLite, plain CSS and JS, no frontend build step). It is a teaching scaffold: much of it is stubs that students fill in as numbered steps. Implement only the step being asked for, and leave the other placeholders in place.

## Commands

Developed on Windows; use `python`, not `python3`.

```
python -m venv venv
venv\Scripts\activate              # PowerShell/cmd; in Git Bash: source venv/Scripts/activate
pip install -r requirements.txt

python app.py                      # debug server at http://127.0.0.1:5001

python -m pytest                   # all tests
python -m pytest tests/test_x.py::test_name   # a single test
```

There are no tests yet. `pytest-flask` is installed and needs an `app` fixture (in `conftest.py`) to provide its `client` fixture. Use `python -m pytest` so that the repo root is importable (`from app import app`). No linter is configured.

## Architecture and current state

- `app.py` creates a module-level `app` and holds all routes; there is no app factory and there are no blueprints.
- **Working:** `/`, `/register` and `/login`, which only render templates (GET).
- **Forms ahead of the backend:** the register and login templates already submit `POST` to those routes, which accept only GET, so submitting returns 405. Both templates render an `error` variable if one is passed.
- **Stub routes** return a plain string naming their step: logout (3), profile (4), add/edit/delete expense (7, 8, 9).
- **`database/db.py`** contains only a comment describing Step 1: `get_db()` (SQLite connection with `row_factory` and foreign keys enabled), `init_db()` (`CREATE TABLE IF NOT EXISTS`) and `seed_db()` (sample development data). The database file is `expense_tracker.db`, which is gitignored.

## Frontend conventions

- Every page extends `templates/base.html` (navbar, footer, fonts) and fills the `title`, `head`, `content` and `scripts` blocks.
- All styles are in `static/css/style.css`, divided by section banner comments. Use the `:root` variables for colors, fonts, radii and widths instead of hard-coded values. Responsive rules are at the end of the file (900px and 600px breakpoints).
- Amounts are displayed in rupees (₹).
- The footer's Terms & Conditions and Privacy Policy links are `href="#"` placeholders until real URLs are provided.
