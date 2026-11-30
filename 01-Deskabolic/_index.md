---
tags: [moc, deskabolic]
fuente: github
fecha: 2026-11-30
---

# Deskabolic

**Deskabolic** (también Deskaholic Labs en los sitios públicos) es mi startup de desarrollo de software. Esta carpeta reúne clientes, proyectos, arquitectura y operaciones. Las notas de `proyectos/` salen de los repos de GitHub (`Joeglz`) el 30 nov 2026.

## Stack que se ve en los repos

### Frontend
- **TypeScript**: lenguaje principal en proyectos recientes
- **React / Next.js / Vite**: FlagPro, citas, deskaholiclabs, cross, medica, evaluaciones
- **HTML/CSS puro**: landings (Wodliseum, Hotel Los Naranjos, mocks de SITRA)
- **Angular** (histórico, 2020–2022): central404, bombardier, la_pharma_front, virtual-gym-front
- **Tailwind CSS**: FlagPro, deskaholiclabs, cross, medica

### Backend
- **Python + Django/DRF + PostgreSQL**: patrón más repetido
- **FastAPI**: medica, kashly, credijusto
- **Hono (Node)**: citas
- **SQL Server**: evaluaciones-backend (excepción)

### Móvil
- **Expo / React Native**: wodliseum_app, hoteles_app, kashly, pickupnot, PickUpAlert

### Infra
- **Coolify** en VPS propio para landings ([[pages]])
- **NaN Cloud** para citas y cross
- Docker Compose + Makefile en casi todos los backends recientes

## Proyectos

Notas en `proyectos/`. Enlaces wiki al nombre del archivo.

### Activos o recientes (2026)

- [[evaluaciones-frontend]] — Front React del sistema de evaluaciones para Avery Dennison.
- [[evaluaciones-backend]] — API Django + SQL Server del mismo sistema.
- [[citas]] — Reserva de citas médicas (Next.js + Hono + Postgres), deploy en NaN y VPS.
- [[FlagPro]] — PWA monorepo para ligas de flag football (Next.js 15 + Django).
- [[FlagPro_Frontend]] — Front Next.js en repo separado (anterior al monorepo).
- [[FlagPro_Backend]] — Back Django en repo separado (anterior al monorepo).
- [[sitra-trato]] — Prototipos HTML de Trato Directo para SITRA Capital Advisor.
- [[pages]] — Documentación de infra Coolify; ya no aloja los sitios.
- [[deskaholiclabs]] — Landing Next.js de deskaholiclabs.com.
- [[hotellosnaranjos]] — Landing estática de hoteleslosnaranjos.com.
- [[wodliseum-landing]] — Landing estática de wodliseum.com.
- [[cross]] — PWA de PRs de CrossFit y calculadora de discos (Vite, IndexedDB).
- [[medica]] — Citas médicas a domicilio (React + FastAPI).
- [[kashly]] — POS con voz (Expo + FastAPI en Fly.io).

### Wodliseum, hoteles y pickup (2025)

- [[wodliseum_app]] — App Expo de WODliseum.
- [[wodliseum]] — Backend Django del SaaS para boxes de CrossFit.
- [[hoteles_app]] — App Expo de check-in hotelero.
- [[hotels_backend]] — API Django de reservaciones y check-in rápido.
- [[pickup-alert-backend]] — API Django de pickup escolar.
- [[pickupnot]] — App Expo PickUpNot.
- [[PickUpAlert]] — App Expo con beacons BLE.

### Históricos (2020–2022)

- [[bombardier]] — Front Angular 13 (README solo de CLI).
- [[central404]] — Front Angular 11.
- [[central404-backend]] — API Django 3.2.
- [[excel_request]] — Script Python sin README (config no leída).
- [[lapharma_backend]] — API Django de La Pharma.
- [[la_pharma_front]] — Front Angular de La Pharma.
- [[credijusto]] — API FastAPI de tipo de cambio USD/MXN.
- [[virtual-gym-front]] — Front Angular de Virtual Gym.
- [[virtual-gym-backend]] — API Node/Express de Virtual Gym.

## Otras carpetas sugeridas

- `Clientes/` — notas por cliente (Avery, SITRA, Hotel Los Naranjos, etc.)
- `Arquitectura/` — decisiones que cruzan repos
- `Marketing/` y `Operaciones/`

## Enlaces relacionados

- [[convenciones-comunes]] — patrones repetidos en stack, lint y deploys
- [[reglas-FlagPro]] — `.cursorrules` de FlagPro
- [[reglas-pages]] — `.cursorrules` de pages
- [[07-Aprendizajes/_index|Aprendizajes técnicos]]
- [[02-Finanzas/_index|Finanzas del negocio]]
- [[05-Ideas/_index|Ideas de productos]]
