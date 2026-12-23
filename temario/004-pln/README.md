# Procesamiento del Lenguaje Natural

## ¿Por qué?

Las expresiones regulares operan sobre la **forma** del texto: detectan si una cadena termina en *-ing*, si empieza por mayúscula, si encaja en el patrón de una fecha. Son una herramienta quirúrgica y precisa, pero tienen un límite estructural: no saben qué es lo que han encontrado.

| Lo que regex puede responder | Lo que regex no puede responder |
|-|-|
| ¿Esta cadena termina en *-ing*? | ¿Es un sustantivo, un verbo o un modificador? |
| ¿Esta palabra empieza por mayúscula? | ¿Es un nombre propio, una sigla o el inicio de frase? |
| ¿Este fragmento tiene la forma de una fecha? | ¿A qué evento se refiere esa fecha? |
| ¿Esta secuencia coincide con el patrón de una URL? | ¿Es la fuente oficial o un enlace de spam? |

El **Procesamiento del Lenguaje Natural (PLN)** opera en el nivel siguiente: no sobre caracteres, sino sobre unidades lingüísticas con atributos: categoría gramatical, tipo de entidad, posición en la estructura de la oración, proximidad semántica con otros términos.

## ¿Qué?

El bloque trabaja tres capacidades de los sistemas PLN modernos, en orden de abstracción creciente:

| Capacidad | Qué hace | Herramienta |
|-|-|-|
| **Tokenización, lematización y categorización gramatical** | Divide el texto en unidades, asigna a cada una su forma de diccionario y su categoría con sus rasgos morfológicos | spaCy |
| **Reconocimiento de Entidades (NER)** | Identifica y clasifica unidades que representan objetos del mundo real: personas, organizaciones, lugares, fechas | spaCy |
| **Extracción terminológica y similitud semántica** | Detecta candidatos a término técnico mediante patrones morfosintácticos; calcula la cercanía de significado entre palabras mediante vectores | spaCy |

La progresión va de la **palabra** (qué forma y qué función tiene cada token) a la **referencia** (a qué objeto del mundo apunta) y al **concepto** (qué significa y con qué se relaciona).

## ¿Para qué?

Para el profesional de la lengua, estas técnicas habilitan tareas que ya forman parte del trabajo en traducción, localización y gestión de contenido:

| Tarea | Técnica PLN implicada |
|-|-|
| Contar frecuencias por palabra y no por forma | Lematización |
| Localizar todas las formas de un verbo irregular en un corpus | Lematización |
| Extraer automáticamente los actores de un corpus de noticias | NER |
| Detectar datos sensibles antes de publicar un documento | NER |
| Construir un glosario de candidatos a términos técnicos en un corpus especializado | Categorización + extracción terminológica |
| Encontrar el equivalente más natural de un término sin conocerlo de antemano | Similitud semántica |

## ¿Cómo?

Las tres sesiones utilizan **spaCy** sobre **Google Colab**, sin instalación local. Cada sesión sigue la misma estructura: introducción conceptual, demostración guiada, sección de auditoría crítica y reto con datos propios.

| Sesión | Tema | Contenido |
|-|-|-|
| [Sesión 1](https://colab.research.google.com/github/mmasias/laet/blob/main/temario/004-pln/sesion1-tokenizacion.ipynb) | Tokenización y lematización | Del carácter a la palabra: por qué `\w+` no basta para cortar un texto, lema, categoría y rasgos morfológicos, frecuencias por lema. Auditoría con homonimia, verbos irregulares, clíticos y neologismos. |
| [Sesión 2](https://colab.research.google.com/github/mmasias/laet/blob/main/temario/004-pln/sesion2-ner.ipynb) | NER y escala | La mirada de la máquina: cómo un modelo identifica entidades sin reglas explícitas. Límites del modelo y auditoría de errores. |
| [Sesión 3](https://colab.research.google.com/github/mmasias/laet/blob/main/temario/004-pln/sesion3-terminologia.ipynb) | Terminología y vectores | De la forma al concepto: extracción de términos complejos por patrones morfosintácticos y similitud semántica mediante representación vectorial. |

### Dinámicas de la sesión 2

- [Anonimización](https://colab.research.google.com/github/mmasias/laet/blob/main/temario/004-pln/sesion2-dinamica1-anonimizacion.ipynb): sustituir entidades por marcadores y evaluar escapes y falsos positivos.
- [Mapa de poder](https://colab.research.google.com/github/mmasias/laet/blob/main/temario/004-pln/sesion2-dinamica2-mapa-poder.ipynb): extraer personas y clasificar quién habla y quién es mencionado.
- [Trampas](https://colab.research.google.com/github/mmasias/laet/blob/main/temario/004-pln/sesion2-dinamica3-trampas.ipynb): diseñar frases que engañen al modelo.
- [Comparación bilingüe](https://colab.research.google.com/github/mmasias/laet/blob/main/temario/004-pln/sesion2-dinamica4-bilingue.ipynb): comparar las entidades detectadas en un texto en español y en inglés.

## ¿Y ahora qué?

La evaluación de traducción automática (BLEU y posedición), que en ediciones anteriores cerraba este bloque, se trabaja en [IA aplicada a la traducción y la enseñanza](../006-ia-aplicada/README.md), junto a la traducción con modelos generativos.

Lenguajes formales relacionados: [JSON](../999-otrosTemas/ulxs/json.md), formato en que se intercambian habitualmente los resultados de análisis / [XML](../999-otrosTemas/ulxs/xml.md), formato de los corpus anotados / [Turtle (RDF)](../999-otrosTemas/ulxs/turtle.md), representación de entidades y relaciones como grafo.
