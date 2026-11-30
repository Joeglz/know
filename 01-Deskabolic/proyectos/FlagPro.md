---
tags: [deskabolic, proyecto, flagpro, pwa, monorepo]
fuente: github
repo: https://github.com/Joeglz/FlagPro
fecha: 2026-11-30
---

# FlagPro

Plataforma web PWA para administrar ligas de flag football y deportes similares: equipos, jugadores, arbitraje digital y un feed interligas de jugadas. Objetivo declarado: profesionalizar la gestión de ligas amateur. En `docs/` también aparecen definiciones bajo el nombre "TuLigaPro".

**Cliente / producto:** producto propio (FlagPro / TuLigaPro). Monorepo actual; hay repos anteriores [[FlagPro_Frontend]] y [[FlagPro_Backend]] (último push en ene 2026).

**Stack:** Next.js 15 (App Router), React, TypeScript, Tailwind + shadcn/ui, TanStack Query, Zustand, Konva/react-konva, Lucide. Backend: Django + DRF, PostgreSQL, Redis, Celery, S3/MinIO opcional. Docker Compose y Makefile.

**Cómo correr:** con Docker, `docker-compose up -d` o `make up`. Front http://localhost:3000, API http://localhost:8000/api, admin `/admin`, docs `/api/docs`. Sin Docker: venv + `pip install -r requirements.txt` + `migrate` + `runserver` en `backend/`; `npm install` y `npm run dev` en `frontend/`. Copiar `.env.example` en cada lado (no leí esos archivos).

**Decisiones / convenciones:** mobile-first; commits `tipo(modulo): descripcion corta`; no usar emojis en commits ni código; responder y documentar en español. Roles: super_admin, league_admin, owner, referee, player. Playbooks estrictamente privados. Árbitros con soporte offline (Service Worker, IndexedDB, sync batch). Hay `.cursorrules` y `.cursor/project_rules.md` (copia en [[reglas-FlagPro]]). Docs de árbitro y pendientes en `docs/`. Roadmap por fases; autenticación y varios módulos aún marcados pendientes en el README.

**Estado:** último push el 9 sep 2026, 12:41 (America/Mexico_City). Repo privado.
