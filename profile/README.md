<p align="center">
  <img src="https://raw.githubusercontent.com/DAWAK-0/.github/main/profile/logo.png" alt="DAWAK logo: a map pin with a medicine capsule inside" width="112">
</p>

# DAWAK (دواك)

**Find a medicine, see which nearby pharmacy actually has it, and reserve it with a pickup code.**

DAWAK is a university graduation project: a patient app, the API behind it, and the web panels that
pharmacies and administrators use.

## The problem

Finding a medicine in Egypt is a phone-call problem: a patient walks or rings several pharmacies to find
one that has the pack in stock. DAWAK turns that into a search over pharmacy inventory that pharmacies
keep up to date themselves, and a reservation that holds the pack for pickup instead of a phone call.

## Stack

| Layer | What it uses |
|---|---|
| API | Python, FastAPI, PostgreSQL with PostGIS, SQLAlchemy, Alembic, Docker |
| Patient app | Flutter (Dart) |
| Web panels | Plain HTML, CSS and JavaScript, no framework and no build step |
| Search and vision | Python: lexical matching plus an E5 hybrid mode; OCR that reads the name on the box; a trained image classifier |

## Repositories

| Repository | What it is |
|---|---|
| [DAWAK-api](https://github.com/DAWAK-0/DAWAK-api) | FastAPI backend: accounts and the three roles, medicine search, pharmacy stock, reservations with a pickup code, pharmacy and admin endpoints |
| [DAWAK-app](https://github.com/DAWAK-0/DAWAK-app) | Flutter app for patients: search, pharmacies on a map with prices, reservation and order flow, box scanning, dose reminders, Arabic and English |
| [DAWAK-ml](https://github.com/DAWAK-0/DAWAK-ml) | The search module and the medicine-box recognition, with the catalogue work and the evaluation results |
| [DAWAK-web](https://github.com/DAWAK-0/DAWAK-web) | Pharmacy panel for uploading stock, and admin panel for pharmacy approvals, orders and reports |
| [DAWAK-docs](https://github.com/DAWAK-0/DAWAK-docs) | Product requirements, the API contract, the written chapters and the presentation |

## Run it locally

The repositories are private; request access, then clone `DAWAK-api` and `DAWAK-ml` next to each other.

1. **API and database**: in `DAWAK-api`, copy `.env.example` to `.env`, set `JWT_SECRET_KEY`, then run
   `docker compose up`. Load the demo data so search has something to return:
   `python -m scripts.seed_demo --data ../DAWAK-ml/data/processed`. Swagger is at
   `http://localhost:8000/docs`.
2. **Patient app**: in `DAWAK-app`, run `flutter pub get` and `flutter run`, with the API already running.
3. **Web panels**: in `DAWAK-web`, run `python -m http.server 5500`, then open
   `http://localhost:5500/pharmacy-panel/inventory-upload/` or `http://localhost:5500/admin-panel/`.

Each repository's README carries its own setup, tests and design notes.

## About

A university graduation project in software engineering, built as five repositories: backend, patient
client, machine learning, web panels and documentation.
