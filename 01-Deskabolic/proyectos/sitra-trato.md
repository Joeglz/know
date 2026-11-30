---
tags: [deskabolic, proyecto, sitra, prototipo]
fuente: github
repo: https://github.com/Joeglz/sitra-trato
fecha: 2026-11-30
---

# sitra-trato

Colección de prototipos UI/UX interactivos para **Trato Directo**, el sistema de citas inmobiliarias de SITRA Capital Advisor. Siete skins del flujo tipo → inmueble → pedir cita.

**Cliente / producto:** SITRA · Grupo Inmobiliario — producto Trato Directo. Demo: https://sitra.deskaholiclabs.com/. Licencia: propiedad de SITRA, uso interno/demos.

**Stack:** HTML5 + CSS3 + JavaScript vanilla; Three.js 0.160 vía CDN en el prototipo 3D; Nginx en producción; Docker; `nixpacks.toml`.

**Cómo correr:** `cd mocks && python3 -m http.server 8000` o `npx serve mocks -p 8000`. Docker: `docker build -t sitra-trato .` y `docker run -p 8080:8080 sitra-trato`.

**Decisiones / convenciones:** cada prototipo es una página HTML autónoma con CSS inline y un `_app.js` compartido (catálogo/router). El prototipo 3D usa geometrías procedurales, no fotogrametría real. Variantes: 3D Miniatures, Dark Luxury, Estudio, Inmersivo, Marketplace, Industrial, Camino.

**Estado:** último push el 8 sep 2026, 14:38 (America/Mexico_City). Repo privado. 49 KB.
