---
tags: [deskabolic, proyecto, hotel, backend]
fuente: github
repo: https://github.com/Joeglz/hotels_backend
fecha: 2026-11-30
---

# hotels_backend

API REST para check-in rápido en hoteles: reservaciones, registro de clientes con selfie y documentación (INE, pasaporte).

**Producto:** backend de [[hoteles_app]].

**Stack:** Python 3.10+, Django 5.2, DRF, SimpleJWT, cors-headers, Pillow, PostgreSQL, gunicorn, whitenoise, Faker, Poetry. Dev: flake8, black, isort, pytest-django. Docker Compose, Dockerfile, `entrypoint.sh`, Makefile.

**Cómo correr:** `make build`, `make up`, `make migrate`, `make createsuperuser`. Endpoints documentados: `/api/reservations/`, `/api/clients/`, `/api/checkins/`. También `make shell`, `make test`, `make lint`.

**Decisiones / convenciones:** hay un `.env` y un `db.sqlite3` en el repo; no los leí. El README todavía habla de clonar a un directorio `hoteles`.

**Estado:** último push el 26 jun 2025, 22:41 (America/Mexico_City). Repo privado.
