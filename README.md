# Skills de Claude

Colección de skills de Claude en español, creadas para Higienova (marca de Inversiones AOS SpA). Cada skill es una carpeta con un archivo `SKILL.md`, que contiene las instrucciones que Claude sigue cuando la tarea coincide con su descripción.

## Skills disponibles

| Skill | Para qué sirve |
|---|---|
| [auditoria-web-completa](auditoria-web-completa/SKILL.md) | Audita un sitio web publicado: revisa los entregables (diseño, responsive, CMS, hosting, formularios, redes y analítica) y la visibilidad en buscadores y en respuestas de IA (SEO técnico, AEO y GEO). Entrega un informe con los hallazgos priorizados y no publica nada sin aprobación. |

## Cómo usar una skill

1. Descarga la carpeta de la skill (o el archivo `SKILL.md`).
2. En Claude, entra a **Configuración › Capacidades › Skills** y súbela.
3. Claude la usará automáticamente cuando la tarea coincida con su descripción. También puedes pedirla por su nombre.

## Cómo agregar una skill nueva

1. Crea una carpeta con el nombre de la skill, en minúsculas y con guiones (por ejemplo, `mi-nueva-skill`).
2. Dentro, crea `SKILL.md` con este encabezado:

```markdown
---
name: mi-nueva-skill
description: Una frase que diga cuándo usar la skill.
---
```

3. Debajo del encabezado, escribe las instrucciones paso a paso.
4. Agrega una fila a la tabla de «Skills disponibles».
