---
tags: [deskabolic, proyecto, api, fastapi]
fuente: github
repo: https://github.com/Joeglz/credijusto
fecha: 2026-11-30
---

# credijusto

API que expone el tipo de cambio USD a MXN desde tres fuentes en un mismo endpoint. README con demo en Heroku (la URL del README puede estar fuera de servicio).

**Stack:** FastAPI (y el `requirements.txt` también lista Django 2.1, Tortoise ORM, uvicorn, redis, slowapi, beautifulsoup4, entre otras). Docker Compose, Dockerfile, `heroku.yml`.

**Cómo correr:** `docker-compose build` y `docker-compose up -d`. Hostname local: http://localhost:8008. Crear usuario en `/users`, autorizar y consultar `/date`. Tests: `pytest app/test.py`. Docs: la URL de Heroku `/docs` citada en el README.

**Estado:** último push el 28 sep 2021, 10:28 (America/Mexico_City). Repo público.
