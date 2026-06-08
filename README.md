# Treasure Hunt — a location-based scavenger-hunt web app

A full-stack **Django** web application where users create, browse, and complete location-based
treasure/scavenger hunts. Built as a team project for UVA's **CS 3240 (Advanced Software Development)**
in Fall 2023 and deployed to Heroku.

> 👥 Five-person team project. · 🗓️ Originally built Sep–Nov 2023. · ☁️ Deployed on Heroku with PostgreSQL.
>
> 📦 *Archival import (2026): re-published from the original course repo as a portfolio piece. Imported as a
> single squashed commit (backdated to the project's end) rather than the full classroom history, and all
> secrets were removed — see "Security notes" below.*

## What it does

- **Create clues / hunts** — users author clues with a title, clue text, a hint, a multiple-choice answer,
  and a map location (latitude/longitude).
- **Interactive map** — clue locations are shown and placed via the **Google Maps JavaScript API**
  (`map.html`, `submit_map.html`).
- **Submission & moderation workflow** — submitted clues move through a `Pending → Accepted / Denied`
  verification flow, with views for reviewing, accepting, and declining submissions (with a decline reason).
- **Play & scoring** — `ClueAttempt` tracks which user attempted which clue, their score, and completion.
- **Messaging** — users can message each other about a submission (`Message` model).
- **Google sign-in** — authentication via `django-allauth` with the Google OAuth provider.

## Tech stack

- **Backend:** Django 4.2, Python
- **Auth:** django-allauth (Google OAuth2)
- **Database:** PostgreSQL in production (via `dj-database-url`), SQLite locally
- **Frontend:** Django templates, Google Maps JS API
- **Deployment:** Heroku (`gunicorn`, `django-heroku`, WhiteNoise for static files)

## Data model (`myapp/models.py`)

| Model | Purpose |
|---|---|
| `Clue` | A hunt clue: text, hint, location (lat/long), answer, author, and verification status. |
| `ClueAttempt` | A user's attempt at a clue — score and completion. |
| `Player` | A player's name and current location. |
| `Message` | A message between two users about a clue submission. |

## Running locally

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt

# Configuration via environment (all optional for local dev):
export SECRET_KEY="any-dev-string"          # falls back to an insecure dev key
export DATABASE_URL="sqlite:///db.sqlite3"   # default; or a Postgres URL
# Google Maps + Google OAuth need your own credentials (see below)

python manage.py migrate
python manage.py runserver
```

Then open http://127.0.0.1:8000/.

## Security notes (for this public archive)

This repo was scrubbed of all credentials before publishing. To run it for real you must supply your own:

- **`SECRET_KEY`** — now read from the environment (`os.environ`), with an insecure dev-only fallback.
- **`DATABASE_URL`** — the original hardcoded Heroku Postgres connection string was **removed**; it's now
  read from the environment.
- **Google Maps API key** — replaced in the templates with the placeholder `YOUR_GOOGLE_MAPS_API_KEY`.
- **Google OAuth client ID/secret** — these were configured through the Django admin (`django-allauth`),
  not committed here; the bundled SQLite database was intentionally excluded.

## Team (UVA CS 3240, Fall 2023)

A collaborative course project by a five-person team (original repo: `uva-cs3240-f23/project-a-18`):

- **Emmett Hannam** ([@Emangrinder](https://github.com/Emangrinder))
- **Hanna Chong** ([@hanna-chong](https://github.com/hanna-chong))
- **Robert Gay** ([@robertgay3](https://github.com/robertgay3))
- **Jack Haddad**
- **Clara Xin** ([@clara-xin](https://github.com/clara-xin))

The implementation reflects the whole team's work across the semester's sprints.

## Notes

Archived here as a portfolio piece, not maintained as a live product.
