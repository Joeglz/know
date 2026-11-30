---
tags: [deskabolic, proyecto, pos, expo]
fuente: github
repo: https://github.com/Joeglz/kashly
fecha: 2026-11-30
---

# kashly

Monorepo de Kashly: app de punto de venta (Expo) y API FastAPI descrita como microservicio de speech-to-text. No hay README en la raíz; la información sale del `Makefile`, `apps/api/pyproject.toml` y `apps/app/`.

**Producto:** Kashly — POS con comandos de voz y búsqueda de productos (el `app.json` pide micrófono y Face ID). Bundle: `io.kashly.app`. Deploy de API en Fly.io; la app tiene `vercel.json`.

**Stack:** API — FastAPI, uvicorn, SQLAlchemy, Alembic, PostgreSQL, OpenAI, Stripe, python-jose, uv, pytest. App — Expo (`apps/app`), con plugins de audio, secure-store y web-browser.

**Cómo correr:** `make api-sync`, `make api-db`, `make api-migrate`, `make api` (uvicorn en :8000). App: `make app-install`, `make app` (`npm start`; i/a/w). También `make api-deploy` / `make api-fly-migrate` y builds EAS (`app-build-ios`, `app-build-android`).

**Decisiones / convenciones:** comandos Make prefijados `api-*` y `app-*`. La API incluye tests (`make api-test`). Hay `PUBLISHING.md` en la app.

**Estado:** último push el 20 ene 2026, 13:50 (America/Mexico_City). Repo privado. Rama default `master`.
