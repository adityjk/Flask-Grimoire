# Flask-Grimoire

A small spellbook: register, log in, and keep the spells you write. Server-rendered Flask — no JavaScript, no API.

## Run it

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/flask --app app db upgrade      # or let SQLAlchemy create the tables
.venv/bin/flask --app app run --debug
# http://127.0.0.1:5000
```

`SECRET_KEY` and `DATABASE_URL` are read from the environment; the fallbacks are development-only (sqlite in `instance/griomoire.db`).

## What is inside

- `Spell` — title, content, timestamp. The timestamp was added by the Alembic migration in `migrations/versions/`, which is why the app ships with migrations instead of `create_all()`.
- `User` — username and a bcrypt hash. Sessions come from `Flask-Login`.
- Routes: `/` (list), `/add_spell` (login required), `/register`, `/login`, `/logout`.
- Templates in `templates/`: `index.html`, `add_spell.html`, `login.html`, `register.html`.

## Known limits

- The database file used to be committed. It is now ignored — `instance/griomoire.db` is local state, not source.
- No tests. The app is small, but the login and form paths deserve at least the same treatment as `manage_gudang`.
- The theme text ("Sir Code-a-Lot") is flavour copy, not a feature.

## License

Not declared yet — add a LICENSE before publishing this as a library.
