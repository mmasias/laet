# Límites de las expresiones regulares

## ¿Por qué?

Una expresión regular que funciona con los ejemplos de partida da una falsa sensación de solución. Con un corpus real aparecen coincidencias que no debían aparecer (falsos positivos) y casos que se escapan (falsos negativos). A veces el patrón se puede mejorar. Otras veces el problema no es el patrón, sino que la tarea pertenece a otro nivel de análisis. Distinguir los dos casos evita horas de ajustes inútiles.

## ¿Qué?

Regex opera sobre la **forma**: secuencias de caracteres. Todo lo que dependa de algo distinto de la forma queda fuera de su alcance:

<div align=center>

| La tarea depende de... | Ejemplo | Por qué regex no basta | Qué usar |
|-|-|-|-|
| Estructura anidada | Etiquetas HTML o XML, paréntesis dentro de paréntesis, subordinadas incrustadas | Regex no puede contar aperturas y cierres ([Gramáticas formales](gramaticas.md)) | Un analizador del formato: [XPath](../999-otrosTemas/ulxs/xpath.md) para XML, una biblioteca de HTML en Python |
| Morfología irregular | Encontrar todas las formas de *ir*: *voy*, *fuimos*, *iremos* | No hay un patrón común a formas que no comparten raíz | Lematización ([PLN](../004-pln/README.md)), que también falla con formas ambiguas como *fue* (*ir* o *ser*) |
| Categoría gramatical | *Infinitivos*: `\b\w+(ar\|er\|ir)\b` captura también *lugar* y *mujer* | El patrón describe una terminación, no una función | Etiquetado de categorías gramaticales ([PLN](../004-pln/README.md)) |
| Referente | *Santander*: ¿ciudad, banco o apellido? | La forma es idéntica en los tres casos | Reconocimiento de entidades ([PLN](../004-pln/README.md)) |
| Sentido o registro | Detectar ironía, adaptar un texto a otro público | No hay forma superficial asociada | [IA generativa](../005-ia/README.md) |

</div>

## ¿Para qué?

Para detectar a tiempo que se ha cruzado el límite. Las señales más habituales:

| Señal | Diagnóstico |
|-|-|
| Cada corrección del patrón arregla un caso y rompe otro | La tarea depende de algo que no está en la forma |
| La lista de excepciones crece más que el patrón | Se está construyendo a mano un diccionario: mejor usar uno existente (un lematizador) |
| El patrón necesita una explicación de varias líneas para entenderse | Conviene dividirlo en varios pasos o cambiar de herramienta |
| El resultado depende del contexto de la frase, no de la palabra | Nivel de PLN o superior |

También hay límites que no son de regex sino del motor que lo ejecuta, y que sí tienen solución cambiando de herramienta:

| Límite | Dónde aparece | Solución |
|-|-|-|
| `\w` no reconoce letras acentuadas | regexr.com en modo JavaScript: *fenómeno* se corta en `fen` y `meno` | Clase explícita `[a-záéíóúüñA-ZÁÉÍÓÚÜÑ]` o un motor con soporte Unicode (Python) |
| No admite referencias retrospectivas (`\1`) | Google Sheets (motor RE2) | [Python](../003-python/README.md) |
| Solo devuelve la primera coincidencia | `REGEXEXTRACT` en Sheets | [Python](../003-python/README.md) |

## ¿Cómo?

Antes de escribir un patrón, conviene responder tres preguntas:

1. **¿Lo que busco se ve en los caracteres?** Si dos casos con la misma forma deben tratarse distinto (*Santander* ciudad y *Santander* banco), regex no es la herramienta.
1. **¿Hay anidamiento?** Si la estructura se abre y se cierra dentro de sí misma, hace falta un analizador.
1. **¿Cuánto error es aceptable?** Para una exploración inicial del corpus, un patrón que acierta en el 90 % de los casos es útil. Para anonimizar datos personales antes de publicar, no lo es.

Una regex imperfecta sigue siendo útil como primer filtro: reduce un corpus de miles de líneas a unas decenas de candidatos que después revisa una persona o una herramienta de más nivel. Muchos flujos profesionales combinan las dos cosas, como se verá en el [cierre](../007-cierre/README.md).

Ejercicio de comprobación con el [corpus de neologismos](corpus-neologismos.md): escribir un patrón para extraer los anglicismos del corpus, anotar tres falsos positivos y tres falsos negativos, y clasificar cada uno según la tabla de ¿Qué?.
