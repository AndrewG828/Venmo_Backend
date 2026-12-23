# Design

Flask routes in `app.py` call a single `DatabaseDriver` in `db.py` (raw SQL, SQLite) with `users`, `transactions` and `friends` tables. Passwords are PBKDF2-SHA256 hashes. A transaction's `accepted` is null (pending), true or false.
