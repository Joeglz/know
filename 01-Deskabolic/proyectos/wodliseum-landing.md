---
tags: [deskabolic, proyecto, landing, wodliseum]
fuente: github
repo: https://github.com/Joeglz/wodliseum-landing
fecha: 2026-11-30
---

# wodliseum-landing

Landing estática de una sola página para la app iOS Wodliseum. HTML/CSS/JS vanilla, sin frameworks ni build.

**Producto:** Wodliseum. Dominio: wodliseum.com. El README apunta al App Store: `https://apps.apple.com/mx/app/wodliseum/id6744903761`. Relacionado con [[wodliseum]] (backend) y [[wodliseum_app]] (app).

**Stack:** HTML, CSS, JavaScript. `site.yml`: mode domain, www true, spa false, build none, output `.`.

**Cómo correr:** `python3 -m http.server 8000` o `npx serve .`. Producción en Coolify (Static Site). El README también documenta Netlify, Vercel, GitHub Pages y ejemplos Nginx/Apache, y aún menciona la ruta `sites/wodliseum` del monorepo viejo.

**Decisiones / convenciones:** mobile-first, modo oscuro (prefers-color-scheme + toggle con localStorage), SEO (OpenGraph, Twitter Cards, JSON-LD SoftwareApplication), acordeón FAQ accesible.

**Estado:** último push el 8 jul 2026, 20:07 (America/Mexico_City). Repo privado.
