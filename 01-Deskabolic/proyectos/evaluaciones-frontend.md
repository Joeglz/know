---
tags: [deskabolic, proyecto, frontend, avery]
fuente: github
repo: https://github.com/Joeglz/evaluaciones-frontend
fecha: 2026-11-30
---

# evaluaciones-frontend

Frontend del Sistema de Evaluaciones, un proyecto de Avery Dennison (el README y los assets mencionan su logo y paleta corporativa rojo `#e12026`). Es una app React + TypeScript creada con Create React App (`react-scripts`).

**Cliente / producto:** Avery Dennison — sistema de evaluaciones (repo de GitHub descrito como "Avery project").

**Stack:** React 19, TypeScript, React Router, Recharts, ExcelJS, jsPDF, xlsx, Playwright para e2e. ESLint con `react-app`. El build copia `public/web.config` al artefacto, pensado para IIS.

**Cómo correr:** `npm install` y `npm start` (http://localhost:3000). El `package.json` declara un proxy a `http://localhost:8000`. Scripts: `npm test`, `npm run e2e`, `npm run build`, `npm run build:prod` (este último fija URLs de API de producción). Variables documentadas en `BACKEND_CONFIG.md`: `REACT_APP_API_BASE_URL` y `REACT_APP_BACKEND_URL`.

**Decisiones / convenciones:** el front habla con `/api/v1`; en desarrollo usa el proxy y en producción las variables de entorno (hay una IP interna hardcodeada en el script `build:prod`). Hay notas de despliegue en `IIS_DEPLOYMENT.md`.

**Estado:** último push el 5 nov 2026, 09:55 (America/Mexico_City). Repo público. Pareja de [[evaluaciones-backend]].
