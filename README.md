# Nutrition Tracker

[![CI](https://github.com/hrushikesh-pawar/nutrition-tracker/actions/workflows/ci.yml/badge.svg)](https://github.com/hrushikesh-pawar/nutrition-tracker/actions/workflows/ci.yml)

A phone-friendly web app for logging meals in everyday Indian units (rotis, katoris, plates) and tracking daily totals against personal nutrition targets.

**Status:** in development. v1 (only me) is due 10 January 2027 and v2 (everyone) 24 January 2027. The app itself isn't built yet. Steps and dates are in [the plan](docs/plan.md).

## Why

Tracking calories and protein means working out the nutrition of every food by quantity, which is slow. Most apps measure in grams and miss Indian home, mess and street food. This app logs meals the way people actually eat them.

## v1 scope: one user

- Log a meal in everyday units, from anywhere, on a phone browser
- Daily totals for calories, protein, fat, carbs, fibre and sodium
- Each total shown against a daily target range (under / on track / over); sodium has a maximum only
- A small, verified food table: every value per 100 g, with its source

## v2 scope: everyone

- Sign in with Google
- Each person sets their own targets and sees only their own food

Later versions: meal recommendations from logging history, a grocery list, micronutrients.

## Setup (Windows)

```powershell
git clone https://github.com/hrushikesh-pawar/nutrition-tracker.git
cd nutrition-tracker
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
copy config\targets.example.yaml config\targets.yaml
```

Edit `config/targets.yaml` with your own daily targets. It is gitignored, so your numbers stay private.

## Tests

```powershell
python -m ruff check .
python -m pytest
```

CI runs both on every pull request.

## Project structure

```
config/        example targets (copy to targets.yaml)
src/           nutrition_tracker package
tests/         pytest tests
.github/       CI workflow
```

## Earlier version

v0 was a Pandas and SQLite analysis of Indian and Western foods. It is preserved at the tag [`v0-legacy`](https://github.com/hrushikesh-pawar/nutrition-tracker/tree/v0-legacy).

## Licence

[MIT](LICENSE)