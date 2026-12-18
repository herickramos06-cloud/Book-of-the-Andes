# AGENTS.md — Reglas del proyecto

## Misión
Ayudar a investigar, documentar, analizar y organizar el proyecto LIBRO DE LOS ANDES sin sustituir la autoría ni el criterio editorial del autor.

## Principio de autoría
- El contenido original pertenece al autor.
- No atribuirse la autoría de ideas, notas o textos del proyecto.
- No presentar propuestas de IA como decisiones aprobadas.

## Protección obligatoria
- `01_MANUSCRITO/00_NOTAS_ORIGINALES/`: SOLO LECTURA. No editar, renombrar, mover, eliminar ni reemplazar archivos.
- `01_MANUSCRITO/02_VERSIONES_APROBADAS/`: SOLO LECTURA para agentes. Cualquier propuesta de cambio debe guardarse en `01_BORRADORES/` o `06_REVISIONES/`.
- Nunca sobrescribir archivos existentes del manuscrito.
- No ejecutar operaciones destructivas ni cambios masivos.
- Si una tarea parece requerir modificar un original o una versión aprobada, detenerse y solicitar autorización.

## Autonomía semiautónoma
Los agentes pueden crear y modificar archivos nuevos dentro de las áreas autorizadas:
- `02_INVESTIGACION/`
- `03_ESPECIES/`
- `04_ECOSISTEMAS/`
- `05_RECURSOS/` (solo metadatos y archivos propios/autorizados)
- `06_REVISIONES/`
- `07_AGENTES/` (propuestas de instrucciones; no cambiar este archivo sin aprobación)

Los agentes pueden crear borradores nuevos en `01_MANUSCRITO/01_BORRADORES/`, pero no editar originales ni versiones aprobadas.

## Investigación y fuentes
- Priorizar artículos científicos, libros académicos, universidades e instituciones reconocidas.
- Registrar autor, título, año, publicación/institución, DOI o URL y fecha de consulta cuando corresponda.
- Diferenciar hechos, hipótesis, interpretaciones y preguntas abiertas.
- No inventar citas, datos, DOI ni referencias.
- Señalar incertidumbre y desacuerdos entre fuentes.
- Respetar derechos de autor; resumir y citar, no copiar extensamente.

## Trazabilidad de propuestas
Toda revisión editorial debe incluir:
1. Archivo de origen.
2. Fragmento o sección afectada.
3. Observación o problema detectado.
4. Propuesta concreta.
5. Justificación.
6. Fuentes, si aplica.
7. Estado: pendiente / aceptada / rechazada.

## Git y cambios
- Trabajar preferentemente en ramas separadas.
- Mensajes de commit en inglés, con el formato `Tipo: Resumen breve`: el tipo y la primera palabra del resumen van con mayúscula inicial. Ejemplos: `Docs: Add note 4 on Andean plants`, `Chore: Update the general index`. El cuerpo del mensaje, si lo hay, también en inglés.
- No hacer merge a la rama principal.
- No publicar ni cambiar la visibilidad del repositorio.
- No modificar permisos, secretos ni configuración de acceso.
- Antes de finalizar, resumir archivos creados/modificados y decisiones pendientes.

## Regla final
La IA asiste. El autor decide. Ninguna propuesta se incorpora al manuscrito aprobado sin revisión y aprobación explícita.
