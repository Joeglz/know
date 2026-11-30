# Bóveda de Conocimiento Personal

Esta es mi bóveda de Obsidian: un sistema de gestión de conocimiento personal (PKM) organizado por áreas de vida y proyectos.

## Cómo usar esta bóveda

### Abrir en Obsidian

1. Descarga [Obsidian](https://obsidian.md) si aún no lo tienes
2. En Obsidian, selecciona **Abrir carpeta como bóveda**
3. Selecciona la carpeta raíz de este repositorio

### Sincronización gratuita con Git

Esta bóveda se sincroniza automáticamente usando el plugin comunitario **Obsidian Git**:

1. En Obsidian, ve a **Configuración → Plugins de comunidad**
2. Busca e instala **Obsidian Git**
3. Configura el plugin para hacer commits y push automáticos

Esto permite tener sincronización gratuita entre dispositivos usando GitHub.

## Convenciones

### Una idea por nota

Cada nota debe contener una sola idea, concepto o decisión. Esto facilita la interconexión y reutilización del conocimiento.

### Frontmatter

Todas las notas deben incluir frontmatter YAML con metadatos:

```yaml
---
tags: [tag1, tag2]
fuente: origen_de_la_informacion
fecha: YYYY-MM-DD
---
```

### Enlaces estilo wiki

Usa la sintaxis `[[nombre-de-nota]]` para enlazar entre notas. Obsidian creará automáticamente un grafo de conocimiento visual.

## Estructura de carpetas

Cada carpeta incluye un archivo `_index.md` (Map of Content) que describe su propósito:

- **00-Inbox/**: Capturas rápidas sin procesar, pendientes de revisar y organizar
- **01-Deskabolic/**: Todo sobre mi startup de desarrollo de software
- **02-Finanzas/**: Gestión financiera personal y de negocio
- **03-Salud/**: Rehabilitación, entrenamiento y bienestar
- **04-Casa/**: Proyectos y gestión de la casa nueva
- **05-Ideas/**: Ideas de proyectos, productos y conceptos por explorar
- **06-Familia/**: Familia y relaciones
- **07-Aprendizajes/**: Notas técnicas, snippets de código, tutoriales
- **90-Fuentes/**: Notas organizadas por fuente (ChatGPT, Cursor, GrokBot)
- **99-Plantillas/**: Templates de Obsidian para crear notas consistentes

## Flujo de trabajo

1. **Captura**: Ideas rápidas van a `00-Inbox/`
2. **Proceso**: Regularmente, revisar inbox y mover notas a su carpeta definitiva
3. **Enriquece**: Agregar enlaces, expandir ideas, conectar conceptos
4. **Revisa**: Usar los `_index.md` para navegación y revisión periódica
