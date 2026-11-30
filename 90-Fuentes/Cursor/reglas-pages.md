---
tags: [cursor, reglas, pages, coolify]
fuente: github
repo: https://github.com/Joeglz/pages
fecha: 2026-11-30
---

# Reglas de Cursor — pages

Copia literal de `.cursorrules` en la raíz de `Joeglz/pages`.

**Fuente:** `.cursorrules`

```
# Cursor Rules para Pages Monorepo

## Formato de Commits

Todos los mensajes de commit DEBEN seguir el formato Conventional Commits:

```
<tipo>(<modulo>): <descripción>
```

### Tipos permitidos:
- `feat`: Nueva funcionalidad
- `fix`: Corrección de bug
- `docs`: Cambios en documentación
- `style`: Cambios de formato (espacios, punto y coma, etc.)
- `refactor`: Refactorización de código sin cambiar funcionalidad
- `perf`: Mejoras de rendimiento
- `test`: Agregar o modificar tests
- `chore`: Tareas de mantenimiento (dependencias, config, etc.)
- `ci`: Cambios en CI/CD

### Módulos:
- `coolify`: Configuración y documentación de despliegue Coolify
- `site-<nombre>`: Cambios en un sitio específico (ej: `site-wodliseum`)
- `config`: Archivos de configuración generales
- `docs`: Documentación
- `assets`: Assets e imágenes

### Ejemplos:
- `feat(site-wodliseum): actualizar landing`
- `docs(coolify): aclarar variables de citas-worker`
- `chore(site-deskaholiclabs): actualizar dependencias next`

### Reglas adicionales:
- La descripción debe estar en minúsculas
- No usar punto al final de la descripción
- La descripción debe ser clara y concisa
- Si el commit afecta múltiples módulos, usar el más relevante o `chore`

## Despliegue (Coolify)

Cada sitio tiene **repo propio** en GitHub. Este repo (`Joeglz/pages`) solo documenta la infra.

Ver **`config/coolify.md`** y la tabla de repos en `README.md`.

```
