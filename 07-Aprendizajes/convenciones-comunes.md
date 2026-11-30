---
tags: [aprendizajes, convenciones, github]
fuente: github
fecha: 2026-11-30
---

# Convenciones comunes en los repos de Joeglz

Patrones que se repiten al leer README, configs y reglas de Cursor de los repositorios propios (cosecha del 30 nov 2026). Solo lo que aparece en los archivos, sin inferencias de negocio.

## Stack

- **Frontends recientes:** TypeScript. Next.js (App Router) en FlagPro, citas y deskaholiclabs; Vite + React en cross y medica; Create React App en evaluaciones-frontend. Landings de marketing en HTML/CSS/JS puro ([[wodliseum-landing]], [[hotellosnaranjos]], mocks de [[sitra-trato]]).
- **Frontends 2020–2022:** Angular 11–13 + Bootstrap, a menudo servidos con un `server.js` de Express y `postinstall: ng build --prod` (central404, bombardier, la_pharma_front, virtual-gym-front). TSLint en los más viejos; ESLint en los nuevos.
- **Móvil:** Expo / React Native (wodliseum_app, hoteles_app, pickupnot, PickUpAlert, kashly). Builds con EAS. Un caso nativo Android/Kotlin en la carpeta `android/` de PickUpAlert (BLE).
- **Backends recientes:** Python. Django + DRF + PostgreSQL es el patrón dominante (FlagPro, wodliseum, hotels_backend, pickup-alert-backend, central404-backend, lapharma, evaluaciones-backend). FastAPI + `uv` en medica y kashly. Citas es la excepción reciente: Hono (Node) + Drizzle + Postgres.
- **Evaluaciones** es la excepción de base de datos: SQL Server (`mssql-django`, pyodbc), no Postgres.
- **Gestión de Python:** Poetry en evaluaciones-backend, wodliseum, hotels_backend, pickup-alert-backend; `uv` en medica y kashly; requirements.txt / Pipenv en repos más viejos.
- **Tiempo real / async:** Redis + Celery (FlagPro); Channels + Redis (wodliseum).

## Linting y calidad

- Front TypeScript: ESLint (`eslint-config-next`, `react-app`, o flat config en cross) y a menudo `tsc --noEmit` / `type-check`.
- Python: black, flake8, isort y a veces mypy (evaluaciones-backend lo declara estricto; hotels_backend trae black/isort/flake8). pytest o pytest-django en varios backends.
- Tests de front: Vitest (citas, cross), Playwright (evaluaciones-frontend, y Remotion/Playwright en cross para TikTok), Karma/Jasmine en Angular.

## Estructura y operación

- **Parejas front/back** o monorepos `frontend/` + `backend/` (FlagPro, citas, medica). Los productos maduros tienen Makefile + Docker Compose (`make up`, `make migrate`, `make logs`).
- **Puertos no estándar** en citas (3080 / 8088 / 5433) y en el contenedor de cross (3080), para no chocar con 3000/5173/8000/5432.
- **Landings** llevan `site.yml` (`mode`, `domain`, `www`, `spa`, `build`, `output`). Antes vivían en el monorepo pages; ahora cada sitio tiene repo propio y [[pages]] solo documenta Coolify.
- **Despliegue:** Coolify en VPS propio para landings (deskaholiclabs.com, wodliseum.com, hoteleslosnaranjos.com); NaN Cloud para citas y cross; Fly.io en la API de kashly; Heroku/Procfile en repos 2021–2022; IIS documentado en evaluaciones-frontend.
- Varios READMEs de landings todavía mencionan rutas `sites/<nombre>` del monorepo antiguo.

## Temas de las reglas de Cursor

Solo dos repos tenían `.cursorrules` o reglas de proyecto: [[reglas-FlagPro]] y [[reglas-pages]]. citas y cross tienen carpeta `.cursor/` con settings/MCP, no reglas.
- **Commits convencionales** `tipo(modulo): descripcion` en ambos. FlagPro prohíbe emojis y pide respuestas en español; pages pide descripción en minúsculas y sin punto final.
- FlagPro además fija mobile-first, feature folders, TypeScript estricto, paleta y roles, y privacidad de playbooks.

## Productos que aparecen agrupados

- **Wodliseum:** landing + app Expo + backend Django.
- **Hoteles Los Naranjos:** landing + app Expo + backend Django de check-in.
- **FlagPro:** monorepo actual más los repos separados FlagPro_Frontend / FlagPro_Backend (más viejos).
- **Pickup escolar:** pickup-alert-backend, pickupnot, PickUpAlert.
- **Citas médicas:** medica (2026-01, FastAPI) y citas (2026-10, Next/Hono).
- **Deskabolic Labs:** landing corporativa + infra en pages + worker de citas en el mismo VPS.
