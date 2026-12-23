# IA aplicada a la traducción y la enseñanza

## ¿Por qué?

Los bloques anteriores presentan cada herramienta por separado y con tareas genéricas. Las dos salidas profesionales más directas de los grados de lenguas, traducir y enseñar, son también los dos ámbitos donde la IA generativa ha cambiado el trabajo con más rapidez: en traducción, la posedición de salida automática es ya una parte habitual de los encargos; en enseñanza, generar material con IA está al alcance de cualquier docente.

En los dos casos el valor profesional no está en obtener el texto, que la máquina produce en segundos, sino en saber encargarlo y en saber evaluarlo.

## ¿Qué?

Dos aplicaciones con la misma estructura: **encargar** a la máquina, **comprobar** de forma mecánica lo que se pueda y **validar** con criterio lingüístico lo que no.

| Aplicación | Qué se encarga | Qué se evalúa |
|-|-|-|
| Traducción y localización | Traducción con motor neuronal y con modelo generativo | Fidelidad, terminología, registro, adaptación al mercado |
| Material didáctico | Ejercicios a partir de un texto | Correspondencia con el texto, unicidad de respuesta, nivel, interés |

## ¿Para qué?

| Tarea profesional | Sesión |
|-|-|
| Decidir si un texto traducido automáticamente merece posedición o retraducción | 1 |
| Clasificar errores de traducción para informar al cliente o mejorar el sistema | 1 |
| Redactar el encargo de traducción para un modelo generativo (público, registro, glosario, variedad) | 1 |
| Producir actividades de vocabulario y comprensión graduadas por nivel | 2 |
| Revisar material generado por IA antes de publicarlo | 2 |

## ¿Cómo?

Dos sesiones en Google Colab. Las traducciones y los ejercicios se obtienen con herramientas web (DeepL, Google Translate, Claude, ChatGPT, Gemini, Le Chat) y se pegan en el notebook para analizarlos. No hace falta ninguna clave de acceso a servicios de pago.

<div align=center>

| Sesión | Contenido |
|-|-|
| [Sesión 1 - Traducción automática](https://colab.research.google.com/github/mmasias/laet/blob/main/temario/006-ia-aplicada/sesion1-traduccion.ipynb) | Principio de BLEU y sus límites, posedición con clasificación de errores, motor neuronal frente a modelo generativo con encargo de localización |
| [Sesión 2 - Material didáctico](https://colab.research.google.com/github/mmasias/laet/blob/main/temario/006-ia-aplicada/sesion2-ensenanza.ipynb) | Ejercicio de huecos generado con IA, comprobación automática de su correspondencia con el texto y validación humana |

</div>

Las técnicas de encargo se trabajan en [IA generativa](../005-ia/README.md); el análisis con spaCy, en [PLN](../004-pln/README.md). El [flujo editorial](../001-introduccion/articulos/flujo-editorial.md) de la introducción es un ejemplo completo de la sesión 2.

## ¿Y ahora qué?

El [cierre](../007-cierre/README.md) aplica regex, PLN e IA generativa sobre un mismo texto.

Lenguajes formales relacionados: [XML](../999-otrosTemas/ulxs/xml.md), base de los formatos de intercambio de memorias de traducción (TMX) y de localización (XLIFF) / [JSON](../999-otrosTemas/ulxs/json.md) y [YAML](../999-otrosTemas/ulxs/yaml.md), formatos habituales de los ficheros de cadenas de las aplicaciones / [Gherkin](../999-otrosTemas/ulxs/gherkin.md), lenguaje natural con estructura formal.
