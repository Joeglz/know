---
tags: [deskabolic, proyecto, citas, monorepo]
fuente: github
repo: https://github.com/Joeglz/citas
fecha: 2026-11-30
---

# citas

Sistema de reserva de citas médicas, mobile-first. Monorepo npm workspaces con frontend Next.js y backend Hono, más un worker de grabación/transcripción.

**Cliente / producto:** producto propio de citas médicas (el README lo despliega en NaN Cloud y en un VPS junto a sitios de Deskaholic Labs). Hay un aviso de no confundirlo con `services/agenda-doctores` de [[pages]].

**Stack:** Next.js (front, puerto 3080), Hono (API, 8088), PostgreSQL / pgvector (local 5433; 5432 en NaN), Drizzle (migraciones), Vitest, Docker (varios Dockerfiles: frontend, backend, worker, dev). WhatsApp vía Twilio (default) o Meta Cloud API. Transcripción y notas con API de NaN.builders. Zona horaria `America/Mexico_City`.

**Cómo correr:** `cp .env.example .env` (y `frontend/.env.local`), `make up`. Front http://localhost:3080, API http://localhost:8088. `make migrate`, `make seed`, `make test`, `make backup`, `make prod-up`, `make remind` (recordatorios WhatsApp 24 h).

**Decisiones / convenciones:** evita puertos 3000, 5173, 8000 y 5432. Conventional Makefile. Docs en `docs/WHATSAPP_SETUP.md` y `docs/superpowers/` (spec, plan MVP y UAT de 2026-06-09). Deploy: dos apps en NaN (`citas` y `citas-api`); el worker (`Dockerfile.worker`, puerto 8090) vive en el VPS documentado por [[pages]], dominio `citas-media.deskaholiclabs.com`. En `.cursor/` solo hay `settings.json` y `mcp.json.example` (no hay reglas de Cursor).

**Estado:** último push el 7 oct 2026, 10:10 (America/Mexico_City). Repo privado.
