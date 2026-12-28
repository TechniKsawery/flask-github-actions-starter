# Flask + pytest + GitHub Actions

[![Run Pytests](https://github.com/TechniKsawery/flask-github-actions-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/TechniKsawery/flask-github-actions-starter/actions/workflows/ci.yml)

Moja pierwsza lekcja GitHub Actions: mała aplikacja Flask z testami, Dockerem i działającym pipeline CI.

## Co zawiera

- [`app.py`](app.py): funkcja `add()` i adres `/health`
- [`tests/`](tests/): dwa testy w pytest
- [`ci.yml`](.github/workflows/ci.yml): przy każdym pushu i pull requeście instaluje zależności i uruchamia testy
- [`compose-pr-check.yml`](.github/workflows/compose-pr-check.yml): przy pull requestach podnosi Docker Compose, sprawdza `/health` i zapisuje logi kontenera

## Uruchomienie

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pytest -q
python app.py                    # http://localhost:8000/health
```

W kontenerze:

```bash
docker compose up -d --build
```

## Co ćwiczyłem

1. Utworzenie brancha i dodanie pierwszego workflow.
2. Otwarcie pull requesta i odczytanie wyników w zakładkach **Checks** i **Actions**.
3. Celowe zepsucie testu, obejrzenie czerwonego pipeline'u i naprawę.
