---
tags: [deskabolic, proyecto, backend, avery]
fuente: github
repo: https://github.com/Joeglz/evaluaciones-backend
fecha: 2026-11-30
---

# evaluaciones-backend

Backend del Sistema de Evaluaciones. Django + Django REST Framework, con SQL Server (mssql-django y pyodbc). El README lo desarrolla con Docker Compose y un `Makefile`.

**Cliente / producto:** Avery Dennison — mismo producto que [[evaluaciones-frontend]] (descripción del repo: "Avery project").

**Stack:** Python 3.11, Django 4.2, DRF, django-cors-headers, django-environ, Pillow, openpyxl. Poetry (`package-mode = false`). Dev: pytest, pytest-django, black (línea 88), flake8, mypy estricto. Docker + Makefile.

**Cómo correr:** `make up` (DB + backend). API en http://localhost:8000, health en `/api/v1/health/`, info en `/api/v1/info/`, SQL Server en localhost:1433. Otros: `make migrate`, `make shell`, `make createsuperuser`, `make logs`, `make load-backup-prod`. En el servidor de producción el README indica usar Poetry (sin Docker): `dumpdata` a `backup_prod.json`. Procedimiento en `docs/backup-produccion.md`. También hay `docs/reglas-negocio/`.

**Decisiones / convenciones:** respaldo de producción vía `dumpdata` versionado en git y recarga local con un script de conversión UTF-8. Hay un `Dockerfile` y `start_backend_service.bat`. No documenté `.env.prod.example` ni el archivo `backup_prod.json` (es un dump grande).

**Estado:** último push el 5 nov 2026, 09:53 (America/Mexico_City). Repo privado.
