---
tags: [deskabolic, proyecto, landing, nextjs]
fuente: github
repo: https://github.com/Joeglz/deskaholiclabs
fecha: 2026-11-30
---

# deskaholiclabs

Landing de Deskaholic Labs: sitio profesional y minimalista. Productos mencionados en el README: Wodliseum y Agenda por WhatsApp.

**Producto:** sitio corporativo de Deskabolic / Deskaholic Labs. Dominio: deskaholiclabs.com. Contacto público en el README: `hola@deskaholiclabs.com`.

**Stack:** Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, lucide-react. Exportación estática (`output: 'export'`, carpeta `out/`). `site.yml`: mode domain, www true, spa true, build nextjs.

**Cómo correr:** `npm install`, `npm run dev` (http://localhost:3000), `npm run build` genera `out/`. El README aún menciona `cd sites/deskaholiclabs` (ruta del monorepo viejo).

**Decisiones / convenciones:** paleta monocromática documentada; `next/image` con `unoptimized: true` por el export estático; deploy en Coolify (repo propio, Auto Deploy a `main`). Guía del VPS en [[pages]].

**Estado:** último push el 8 jul 2026, 20:07 (America/Mexico_City). Repo privado.
