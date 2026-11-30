---
tags: [deskabolic, proyecto, pwa, crossfit]
fuente: github
repo: https://github.com/Joeglz/cross
fecha: 2026-11-30
---

# cross

PWA mobile-first para PRs de CrossFit y calculadora de progresiones con discos. SPA estática, sin backend; los datos viven en IndexedDB (Dexie) en el navegador.

**Producto:** app propia de PRs/progresiones (descripción del repo: "pr's").

**Stack:** React 19, TypeScript, Vite, React Router, Tailwind 4, Dexie, driver.js, vite-plugin-pwa, Vitest, ESLint. Dev: Remotion y Playwright para un flujo TikTok (`tiktok:record`, `tiktok:render`). Dockerfile + nginx, puerto contenedor 3080.

**Cómo correr:** `npm ci` y `npm run dev` (Vite con `--host`). Tests: `npm test`. Deploy en NaN Cloud (`Joeglz/cross`, rama `main`, Dockerfile `./Dockerfile`, puerto 3080). Build manual: `docker build -t cross .` y `docker run --rm -p 3080:3080 cross`.

**Decisiones / convenciones:** no hay variables de entorno obligatorias. En `.cursor/` solo hay `mcp.json` y `settings.json` (no reglas). Hay `docs/superpowers/`.

**Estado:** último push el 18 jun 2026, 16:08 (America/Mexico_City). Repo privado.
