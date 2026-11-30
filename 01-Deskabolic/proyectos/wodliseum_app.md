---
tags: [deskabolic, proyecto, wodliseum, expo]
fuente: github
repo: https://github.com/Joeglz/wodliseum_app
fecha: 2026-11-30
---

# wodliseum_app

App móvil de WODliseum (Expo / React Native). El `README.md` de la raíz es un leftover de un paquete npm ajeno (`with-router`) y no describe el producto; los hechos salen de `package.json` y `app.config.js`.

**Producto:** WODliseum (slug `wodliseum`, versión de Expo 1.0.5, versionCode Android 4). Bundle `com.pekklez.WODliseum`. Relacionado con [[wodliseum]] y [[wodliseum-landing]].

**Stack:** Expo 54, expo-router, React 19, React Native 0.81, TypeScript, Stripe React Native, axios, date-fns, expo-camera/av/video, calendarios, YouTube iframe, Async Storage, EAS (`eas.json`, `.easignore`).

**Cómo correr:** `npm start` / `expo start`, `expo run:ios`, `expo run:android`. En producción `app.config.js` usa API `https://wodliseum.com`; en desarrollo cae a `process.env.API_URL` o un host de LAN. Hay `.env.example` (no copié valores). Stripe vía `STRIPE_PUBLISHABLE_KEY`.

**Decisiones / convenciones:** scheme `wodliseum`; permisos de cámara, micrófono y galería en textos en español; merchant Stripe `merchant.com.pekklez.WODliseum`; Google Pay habilitado.

**Estado:** último push el 18 dic 2025, 19:34 (America/Mexico_City). Repo privado.
