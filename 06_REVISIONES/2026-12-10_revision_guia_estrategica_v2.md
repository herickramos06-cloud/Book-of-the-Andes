# Informe de revisión

- Fecha: 2026-12-10
- Agente: Claude (auditor científico y editorial), a pedido del autor
- Archivo de origen: `auditoria-andes.html` (guía estratégica v2, entregada por el autor; el original quedó sin tocar en su carpeta de descargas)
- Sección revisada: documento completo, contrastado con las tres notas originales y con `00_GESTION/`

## Resumen

La guía v2 es sólida en estrategia y sus cálculos son correctos, pero chocaba con el proyecto en tres puntos (ritmo de trabajo, índice y cobertura de la vida andina) y tenía cinco datos incorrectos. El autor pidió corregirla y dejarla de acuerdo con los documentos del proyecto. El resultado es la guía v3 (`00_GESTION/GUIA_ESTRATEGICA_v3.html`) y el índice maestro v2 (`00_GESTION/INDICE_MAESTRO.md`).

Lo que se comprobó y está bien: las tablas de regalías, el punto de equilibrio, los totales del presupuesto, el conteo de palabras, la banda de precio del 70 % hasta US$ 12,99 desde el 7 de julio de 2026, los datos del libro de Princeton y el nombre actual del agregador de audio.

Lo que no se pudo verificar y sigue como referencia orientativa: las cifras de tamaño de mercado, las tasas de INDECOPI, los plazos de la BNP y los costos de imprenta y de narración. La propia guía pide confirmarlos antes de decidir.

## Observaciones

| Tipo | Ubicación en la guía v2 | Hallazgo | Justificación / fuente | Propuesta | Estado |
|---|---|---|---|---|---|
| Choque con el proyecto | Cabecera, anexo 06A, secciones 12 y 17 | Suponía escribir a diario y publicar en 9–14 meses | El plan aprobado son dos sesiones de una hora por semana | Recalcular plazos con tres escenarios (A, B y C) | Aplicada en v3 y en el plan de trabajo |
| Choque con el proyecto | Sección 06 y anexo 06A | Índice de 18 capítulos distinto del índice provisional y de las notas | Notas 1, 2 y 3; `INDICE_GENERAL.md` v1 | Índice maestro v2 de 23 capítulos como referencia única | Aplicada; aceptada por el autor el 2026-12-17 |
| Vacío de contenido | Anexo 06A, Parte II | Sin hongos ni microorganismos, sin extinciones, y animales y plantas en un solo capítulo | Nota 2 menciona los cuatro grupos y las especies extintas | Capítulos 7, 8, 9 y 11 | Aplicada |
| Vacío de contenido | Anexo 06A | Sin lugar para la tesis de las conexiones ni para la altura | Nota 1 | Introducción y capítulo 4 | Aplicada |
| Error probable | Anexo 06A, cap. 13 | El maíz figuraba entre los cultivos domesticados en los Andes | Se domesticó en Mesoamérica; en los Andes se diversificó. Falta fijar la fuente arqueobotánica | Separarlo como tema propio y dejar la fuente como dato a verificar | Aplicada (cap. 18) |
| Simplificación que necesita matiz | Anexo 06A, cap. 4 | Pulgar Vidal reducido a cinco pisos y presentado como marco general | Su propuesta tiene ocho regiones y está pensada para el Perú | Citar las ocho y añadir un marco para toda la cordillera | Aplicada (cap. 5) |
| Error probable | Sección 04 | «The Andes: A Geographical Portrait» descrito como obra colectiva | Springer lo lista con dos autores: Axel Borsdorf y Christoph Stadel, 2015 | Corregir la autoría | Aplicada |
| Simplificación que necesita matiz | Anexo 06A, cap. 14 | Moray agrupado con las obras hidráulicas | Son terrazas circulares; su función se debate. El ejemplo hidráulico es Tipón | Moray pasa al cap. 18 con el debate señalado; Tipón queda en el 19 | Aplicada |
| Afirmación que requería fuente | Sección 09 | «Verificar si Perú está habilitado» en ACX | ACX solo admite titulares de EE. UU., Reino Unido, Canadá e Irlanda (ayuda de KDP y ACX, consultada el 2026-12-10) | Indicar que no está habilitado y que la vía es un agregador | Aplicada |
| Simplificación que necesita matiz | Sección 10 | «Declarar el contenido generado con IA», sin más | KDP distingue contenido generado (se declara) de asistido (no se declara). Conviene releer la política vigente antes de publicar | Explicar la diferencia y enlazarla con la regla de autoría del proyecto | Aplicada |
| Simplificación que necesita matiz | Sección 09 | «Más de ~30 MB» como umbral en que conviene el 35 % | El cálculo da unos 33 MB a US$ 9,99 y unos 43 MB a US$ 12,99 | Precisar | Aplicada |
| Mejora sugerida | Secciones 10, 17 y 19 | Marca e ISBN en el primer mes | Aún no hay título; el ISBN va ligado a título y formato y se obtiene en días | Pedirlos con el título cerrado | Aplicada (es opinión, no error) |
| Mejora sugerida | Anexo 06A, cap. 13 | Faltaba el control vertical de los pisos ecológicos | Concepto de John Murra; conecta con la Nota 1 | Añadirlo como tema, con la edición a citar como dato a verificar | Aplicada (cap. 18) |
| Aclaración | Sección 07 y pie | El «comité de expertos» es simulado | Lo dice el pie de la propia guía | Hacerlo visible en la sección de calidad científica | Aplicada |

## Cambios aplicados

Con autorización del autor, dada el 2026-12-10:

- Creados: `00_GESTION/INDICE_MAESTRO.md`, `00_GESTION/GUIA_ESTRATEGICA_v3.html` y este informe.
- Actualizados: `00_GESTION/INDICE_GENERAL.md`, `00_GESTION/PLAN_DE_TRABAJO.md`, `00_GESTION/REGISTRO_DE_DECISIONES.md` y `README.md`.
- Sin tocar: las notas originales, `AGENTS.md` y el archivo original de la guía v2.

En la guía v3 cambian, además de lo listado arriba: el número de capítulos en todas las secciones, la extensión total (50.000–76.000 palabras), la duración y el costo del audiolibro (5,5–8,5 horas; S/ 2.000–12.600), el ritmo por capítulo (de días a sesiones), las fases del roadmap y del marketing (de meses fijos a plazos relativos), una fila nueva en la matriz de riesgos y una acción crítica nueva. Las casillas de avance empiezan de cero porque cambió la numeración.

## Preguntas para el autor

Son las nueve decisiones pendientes listadas en `00_GESTION/REGISTRO_DE_DECISIONES.md`. Las dos que más condicionan el resto: aprobar el índice maestro y elegir el escenario de ritmo.

## Fuentes consultadas el 2026-12-10

| Autor / entidad | Título | DOI / URL |
|---|---|---|
| Amazon KDP | Opciones de regalías de eBooks | https://kdp.amazon.com/help/topic/G200634560 |
| Amazon KDP | Requisitos para publicar audiolibros con ACX | https://kdp.amazon.com/en_US/help/topic/G201014330 |
| ACX | What is ACX | https://help.acx.com/s/article/what-is-acx |
| Springer | The Andes: A Geographical Portrait (Borsdorf y Stadel, 2015) | https://link.springer.com/978-3-319-03529-1 |
| Princeton University Press | Birds of the Tropical Andes (Deutsch y Parr, 2025) | https://press.princeton.edu/books/ebook/9780691260952/birds-of-the-tropical-andes-0 |
| Reedsy | Reseña de Voices by INaudio | https://reedsy.com/blog/voices-by-inaudio-review/ |

Los puntos sobre el maíz, Pulgar Vidal, Moray, Murra y la política de IA de KDP se señalan a partir de conocimiento general, sin fuente consultada en esta revisión. Por eso figuran en el índice maestro como datos a verificar, con la fuente por fijar en la investigación de cada capítulo.

## Estado

Cambios aplicados a pedido del autor. El índice maestro v2 fue aceptado por el autor el 2026-12-17; la guía v3 sigue como propuesta hasta que confirme que sustituye a la v2.
