---
tags: [cursor, reglas, flagpro]
fuente: github
repo: https://github.com/Joeglz/FlagPro
fecha: 2026-11-30
---

# Reglas de Cursor — FlagPro

Copia literal de `.cursorrules` (raíz del repo). También existe `.cursor/project_rules.md` (~16 KB) y `.cursor/commands/`; no se volcó el archivo largo para mantener el import bajo 60 KB. El contenido de `project_rules.md` se solapa en gran medida con este archivo.

**Fuente:** `.cursorrules`

```
# FlagPro - Cursor Rules

## Contexto del Proyecto

FlagPro es una plataforma web PWA (Progressive Web App) para administrar ligas de flag football y deportes similares. El objetivo es profesionalizar la gestión de ligas amateurs con herramientas completas de organización, transparencia y visibilidad.

## Stack Tecnológico

### Frontend
- **Framework**: Next.js 15 con App Router
- **Librería**: React
- **Estilos**: Tailwind CSS + shadcn/ui
- **Estado remoto**: TanStack Query (React Query)
- **Estado local**: Zustand
- **Canvas editor**: Konva.js o react-konva
- **PWA**: Service Worker + manifest.json
- **Iconos**: Lucide React

### Backend
- **Framework**: Django + Django REST Framework (DRF)
- **Base de datos**: PostgreSQL
- **Cache/Cola**: Redis
- **Tareas asíncronas**: Celery + Redis
- **Storage**: S3/MinIO para PDFs e imágenes

## Principios de Desarrollo

### Frontend
- **Mobile-first**: Todo el diseño debe pensarse primero para móvil
- **Feature folders**: Organización por features, no por tipos de archivos
- **SSR/ISR**: Usar para páginas públicas (FYP, perfiles, jornadas)
- **Componentes modulares**: Reutilizables y orientados a features
- **Manejo de roles**: Mediante datos de `/auth/me` en el frontend

### Backend
- **REST API**: Todos los endpoints siguen REST conventions
- **Autenticación**: JWT en cookies HttpOnly o sesiones Django + CSRF
- **Seguridad**: 
  - Cookies HttpOnly para tokens
  - Protección CSRF
  - Rate-limiting con Redis
  - Sanitización de oEmbed HTML
- **Logs**: Estructurados en JSON con auditoría de eventos críticos

### Estilos y Diseño
- **Paleta principal**:
  - Primary: `#1E6AFF`
  - Secondary: `#FF8A24`
  - Accent: `#2DD168`
  - Neutrals: 900, 700, 500, 200, 50
- **Tipografía**: Inter (semibold para títulos, regular para cuerpo)
- **Bordes**: `rounded-xl` para cards, `rounded-full` para chips y avatares
- **Sombras**: `shadow-lg` para cards, `shadow-md` para botones
- **Breakpoints**: sm (640px), md (768px), lg (1024px), xl (1280px), 2xl (1536px)

## Convenciones de Código

### Nomenclatura
- **Componentes**: PascalCase (ej: `TeamCard.tsx`)
- **Funciones/hooks**: camelCase (ej: `useMatchData.ts`)
- **Archivos**: kebab-case para utilidades (ej: `format-date.ts`)
- **Variables**: camelCase
- **Constantes**: UPPER_SNAKE_CASE

### Estructura de Archivos
```
frontend/
  app/                    # Next.js App Router
    (routes)/            # Rutas agrupadas
  components/
    features/            # Componentes por feature
      teams/
      players/
      matches/
    ui/                  # Componentes shadcn/ui
  lib/
    api/                # Clientes API
    utils/              # Utilidades
  stores/               # Zustand stores
  types/                # TypeScript types

backend/
  apps/
    core/               # Core de Django
    api/                # DRF serializers/views
  models/               # Modelos Django
  utils/                # Utilidades backend
```

## Roles y Permisos

El sistema tiene los siguientes roles:
- **Super Admin**: Gestión de ligas y licencias
- **Admin de Liga**: Configuración y administración de una liga
- **Dueño/Coach**: Gestión de equipos y playbooks
- **Jugador**: Perfil y jugadas IG
- **Árbitro**: Panel de partidos y actas
- **Público**: Acceso de solo lectura

## Módulos Principales

1. **Ligas y Categorías**: Gestión de ligas y sus categorías
2. **Equipos**: Rosters, playbooks privados, jugadas IG
3. **Jugadores**: Perfiles, jugadas IG, visibilidad
4. **Playbooks**: Editor de jugadas con canvas (Konva)
5. **Árbitros y Partidos**: Registro en vivo, actas digitales
6. **Calendario**: Jornadas, playoffs, reprogramaciones
7. **FYP**: Feed interligas de jugadas IG públicas
8. **Pagos**: Registro administrativo (no procesamiento)

## Consideraciones Especiales

### Privacidad
- Los playbooks son **estrictamente privados** por equipo
- En vistas públicas solo se muestra el nombre de la jugada, nunca el diagrama
- Las jugadas IG requieren aprobación del jugador para FYP

### Offline (Árbitros)
- Service Worker para caching
- IndexedDB para eventos del partido
- Sincronización batch con `/matches/{id}/events/bulk`
- Resolución de conflictos: backend como fuente de verdad

### Instagram Integration
- Solo posts públicos
- Usar Instagram oEmbed API
- Sanitizar HTML antes de guardar
- Marcar como `broken` si el post se vuelve privado

## Convenciones de Git

### Formato de Commits
Los mensajes de commit deben seguir el formato:
```
tipo(modulo): descripcion corta
```

**Tipos permitidos:**
- `feat`: Nueva funcionalidad
- `fix`: Corrección de bug
- `refactor`: Refactorización de código
- `docs`: Cambios en documentación
- `style`: Cambios de formato (espacios, comas, etc.)
- `test`: Agregar o modificar tests
- `chore`: Tareas de mantenimiento

**Ejemplos:**
- `feat(auth): agregar login con JWT`
- `fix(teams): corregir validación de roster`
- `refactor(api): mejorar estructura de serializers`

**Importante:** 
- NO usar emojis en los commits ni en el código
- La descripción debe ser corta (máximo 72 caracteres recomendado)
- El módulo debe ser específico (auth, teams, matches, etc.)

## Pautas Generales

- **NO usar emojis**: No incluir emojis en commits, código, comentarios o mensajes
- Siempre responder en español
- Priorizar experiencia móvil
- Usar TypeScript estricto
- Validar datos en frontend y backend
- Implementar manejo de errores adecuado
- Seguir principios SOLID y DRY
- Documentar funciones complejas
- Escribir código limpio y legible

```
