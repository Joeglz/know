---
tags: [deskabolic, infra, coolify, despliegue]
fuente: github
repo: https://github.com/Joeglz/pages
fecha: 2026-11-30
---

# pages

Repo de documentación de infraestructura web en Coolify (VPS propio). Ya no es un monorepo de sitios: cada sitio vive en su propio repositorio.

**Qué cubre:** tabla de repos y dominios — [[wodliseum-landing]] (wodliseum.com), [[hotellosnaranjos]] (hoteleslosnaranjos.com), [[deskaholiclabs]] (deskaholiclabs.com), worker de [[citas]] (citas-media.deskaholiclabs.com). Contenido: `config/coolify.md`, `config/site.yml.template`, notas en `services/citas-worker/`.

**Cómo usarlo:** instalar Coolify (guía en `config/coolify.md`), conectar GitHub, crear un recurso por repo, Auto Deploy.

**Decisiones / convenciones:** Conventional Commits documentados en `.cursorrules` (copia en [[reglas-pages]]). Un recurso Coolify por repo, no subcarpetas de monorepo. Metadatos de sitio vía `site.yml` en cada repo de landing.

**Estado:** último push el 8 jul 2026, 20:09 (America/Mexico_City). Repo privado.
