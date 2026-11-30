---
tags: [deskabolic, proyecto, wodliseum, backend]
fuente: github
repo: https://github.com/Joeglz/wodliseum
fecha: 2026-11-30
---

# wodliseum

Backend Django del SaaS para administrar boxes de CrossFit/gimnasios (`pyproject.toml`: "Saas to manage crossfit/gyms box"). El README de la raíz está vacío. Descripción del repo: "crossapp". Apps Django visibles: `users`, `business`, `exercises`, `workouts`.

**Producto:** backend de [[wodliseum_app]] / marca Wodliseum.

**Stack:** Python >=3.12, Django 5.1, DRF, SimpleJWT, PostgreSQL (dj-database-url, psycopg2), cors-headers, gunicorn, whitenoise, Cloudinary, Pillow, Channels + Redis + Daphne, crispy-bootstrap5, Stripe. Poetry. Docker Compose y Makefile.

**Cómo correr:** `make up` (compose + logs de `web`), `make migrate`, `make superuser`, `make setup` (up + migrate + superuser). Shell, tests y `reset-db` también están en el Makefile. Hay `.env.example` (no copié valores) y un directorio `.github/`.

**Decisiones / convenciones:** migraciones por app (`makemigrations-users`, etc.). Pagos con Stripe y media en Cloudinary.

**Estado:** último push el 18 dic 2025, 19:34 (America/Mexico_City). Repo privado.
