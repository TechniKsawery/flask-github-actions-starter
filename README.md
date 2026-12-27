# GitHub Actions — lekcja 1

Repozytorium z lekcji o GitHub Actions: aplikacja Flask z testami w pytest, Dockerem i gotowym pipeline CI.

## Co zawiera
- prosta aplikacja Flask (`add()` i endpoint `/health`),
- 2 testy w `pytest`,
- `Dockerfile` i `docker-compose.yml`,
- dwa workflow GitHub Actions:
  - `ci.yml` — instaluje zależności i uruchamia `pytest` na `push` i `pull_request`,
  - `compose-pr-check.yml` — podnosi `docker compose` i sprawdza `/health` przy pull requestach.

## Co było celem lekcji
Dodać pierwszy pipeline CI, który uruchamia się na `push` i `pull_request`, instaluje zależności i uruchamia testy `pytest`. Ten etap jest już gotowy — oba workflow znajdziesz w zakładce **Actions**.

## Uruchomienie lokalne
```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
pytest -q
python app.py
```

## Uruchomienie w Dockerze
```bash
docker build -t gha-lesson-1 .
docker run -p 8000:8000 gha-lesson-1
```

## Uruchomienie w Docker Compose

```bash
docker compose up -d
```

## Przykładowy przebieg pracy na lekcji
1. Utwórz branch `feature/first-ci`.
2. Dodaj plik `.github/workflows/ci.yml`.
3. Wypchnij branch do GitHuba.
4. Otwórz Pull Request.
5. Sprawdź wynik pipeline'u w zakładce **Checks** i **Actions**.
6. Celowo zepsuj test, zobacz czerwony pipeline, napraw i ponów.

## Status

[![Run Pytests](https://github.com/TechniKsawery/flask-github-actions-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/TechniKsawery/flask-github-actions-starter/actions/workflows/ci.yml)
