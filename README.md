# LIBRO DE LOS ANDES

Proyecto de divulgación científica y narrativa sobre la cordillera de los Andes, sus sistemas naturales, biodiversidad, culturas y relaciones socioambientales.

## Estado
- Repositorio: privado inicialmente.
- Formato principal: Markdown (`.md`).
- Control de versiones: Git.
- Sesiones editoriales: martes y jueves, 8:00–9:00 p. m. (hora local).
- Principio de autoría: las notas originales y los textos aprobados no se modifican sin autorización explícita.
- Estrategia de publicación (por confirmar): digital primero (ebook, luego audiolibro, edición física opcional).
- Índice: v2 de 6 partes y 23 capítulos, aprobado por el autor el 2026-12-17.

## Documentos clave

| Documento | Para qué sirve |
|---|---|
| [00_GESTION/INDICE_MAESTRO.md](00_GESTION/INDICE_MAESTRO.md) | Índice detallado: temas, subtemas, datos a verificar, imágenes y revisor de cada capítulo. Es la referencia. |
| [00_GESTION/INDICE_GENERAL.md](00_GESTION/INDICE_GENERAL.md) | El mismo índice, resumido y con casillas de avance. |
| [00_GESTION/GUIA_ESTRATEGICA_v3.html](00_GESTION/GUIA_ESTRATEGICA_v3.html) | Estrategia editorial y comercial (mercado, formatos, costos, impuestos, roadmap). Se abre en el navegador. |
| [00_GESTION/PLAN_DE_TRABAJO.md](00_GESTION/PLAN_DE_TRABAJO.md) | Sesiones, ciclo por capítulo, escenarios de plazo y fases. |
| [00_GESTION/REGISTRO_DE_DECISIONES.md](00_GESTION/REGISTRO_DE_DECISIONES.md) | Decisiones aprobadas, propuestas y pendientes. |
| [AGENTS.md](AGENTS.md) | Reglas para los agentes de IA. |

## Estructura

| Directorio | Propósito |
|---|---|
| `00_GESTION/` | Planificación, índices, guía estratégica, calendario y decisiones editoriales. |
| `01_MANUSCRITO/00_NOTAS_ORIGINALES/` | Transcripciones fieles de las notas originales. Solo lectura para agentes. |
| `01_MANUSCRITO/01_BORRADORES/` | Borradores y propuestas editoriales. |
| `01_MANUSCRITO/02_VERSIONES_APROBADAS/` | Textos aprobados por el autor. |
| `02_INVESTIGACION/` | Investigaciones, fuentes, datos y bibliografía. |
| `03_ESPECIES/` | Fichas de animales, plantas, hongos y microorganismos. |
| `04_ECOSISTEMAS/` | Documentación de ecosistemas y ambientes andinos. |
| `05_RECURSOS/` | Fotografías, mapas, diagramas e ilustraciones. |
| `06_REVISIONES/` | Auditorías científicas y propuestas de revisión. |
| `07_AGENTES/` | Roles, protocolos y plantillas para agentes. |

## Flujo de trabajo

1. Investigar y documentar en las carpetas autorizadas.
2. Crear propuestas en borradores o revisiones; nunca sobrescribir originales.
3. Revisar cambios mediante Git.
4. El autor decide qué propuestas se incorporan al manuscrito.
5. Integrar cambios aprobados mediante commits.

## Inicio rápido

```bash
git init
git add .
git commit -m "chore: initialize Libro de los Andes repository"
```

Antes de publicar el repositorio, revisar derechos de uso de imágenes, textos de terceros y bibliografía. Mantenerlo privado mientras se organiza el material.
