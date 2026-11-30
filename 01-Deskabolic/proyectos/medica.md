---
tags: [deskabolic, proyecto, citas, fastapi]
fuente: github
repo: https://github.com/Joeglz/medica
fecha: 2026-11-30
---

# medica

Sistema de gestión de citas médicas a domicilio, con frontend React y backend FastAPI. Monorepo con carpetas `frontend/` y `backend/`.

**Producto:** gestión de citas a domicilio (asignación de personal, chats, dashboard, mapas). Es un predecesor o línea distinta de [[citas]] (este repo es FastAPI + Vite; citas es Next + Hono y tiene activity más reciente).

**Stack:** React 18, TypeScript, Vite, Tailwind, React Router, Leaflet + OpenStreetMap. Backend: FastAPI, PostgreSQL, SQLAlchemy, Alembic, JWT, geocoding con Nominatim, `uv` como gestor. Docker Compose opcional. Scripts npm en la raíz para instalar/correr ambos lados.

**Cómo correr:** frontend `cd frontend && npm install && npm run dev` (http://localhost:5173). Backend: `cd backend && uv sync && make up` (API http://localhost:8000, docs `/docs`). Copiar `.env.example` en cada lado (no copié valores). `uv run alembic upgrade head` e `init_db.py` crean datos iniciales (el SETUP.md lista usuarios demo; no reproduzco contraseñas).

**Decisiones / convenciones:** el SETUP.md marca como pendientes integrar el front con el backend (aún hay store mock), autenticación en el front, tests y un Compose más completo.

**Estado:** último push el 27 ene 2026, 13:29 (America/Mexico_City). Repo privado.
