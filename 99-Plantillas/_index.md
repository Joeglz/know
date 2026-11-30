# 📋 Plantillas

## Propósito

Templates de Obsidian para crear notas consistentes. Estas plantillas aseguran que todas las notas tengan la estructura y metadatos necesarios.

## Plantillas disponibles

### 📄 `nota.md`

Template general para cualquier nota. Incluye:
- Frontmatter con tags, fuente y fecha
- Secciones: Contexto, Contenido principal, Enlaces relacionados
- Área de próximos pasos (opcional)

**Uso**: Para cualquier nota estándar.

### 🎯 `decision.md`

Template estructurado para documentar decisiones importantes. Incluye:
- Contexto de la decisión
- Opciones consideradas (pros/contras)
- Decisión tomada y razonamiento
- Consecuencias esperadas
- Criterios de revisión

**Uso**: Para decisiones de negocio, arquitectura, compras importantes, etc.

## Cómo usar templates en Obsidian

### Configuración inicial

1. Ve a **Configuración → Plugins principales**
2. Activa el plugin **Plantillas**
3. En la configuración del plugin, establece:
   - **Carpeta de plantillas**: `99-Plantillas`

### Usar un template

1. Crea una nueva nota
2. Presiona `Ctrl/Cmd + P` para abrir la paleta de comandos
3. Busca "Plantillas: Insertar plantilla"
4. Selecciona el template que necesitas

### Variables de Obsidian

Los templates usan estas variables que Obsidian reemplaza automáticamente:

- `{{date}}`: Fecha actual en formato YYYY-MM-DD
- `{{time}}`: Hora actual
- `{{title}}`: Título de la nota actual

## Crear nuevas plantillas

Puedes crear tus propias plantillas:

1. Crea un archivo `.md` en esta carpeta
2. Define la estructura que quieres reutilizar
3. Usa variables `{{...}}` donde necesites valores dinámicos
4. ¡Listo! Ya aparecerá en la lista de templates

## Ejemplos de uso

### Template nota.md
Úsalo para:
- Capturas de conocimiento
- Resúmenes de artículos
- Notas de reuniones
- Aprendizajes técnicos

### Template decision.md
Úsalo para:
- Decisiones arquitectónicas
- Elección de tecnologías
- Compras importantes
- Estrategias de negocio
- Cambios de proceso

---

**Plantillas disponibles**: 2
