# Venmo backend

Flask + SQLite API for a peer-to-peer payments exercise: `app.py` (routes), `db.py` (SQL), port 8000.

## Rules

- 

## Facts

- Needs `PASSWORD_SALT` and `NUMBER_OF_ITERATIONS` at import (`.env` or environment).
- `db.py` opens `venmo.db` in the working directory, and that file is committed. Run from a temp copy.
- Completing a payment emails through SendGrid. Keep `SENDGRID_API_KEY` unset and block outbound traffic when testing.

To prove a change works, follow `.claude/skills/verify/SKILL.md`.

Product: `docs/PRODUCT.md`. Design: `docs/DESIGN.md`.
