# Cierre: un texto, tres herramientas

## ¿Por qué?

Regex, PLN e IA generativa se han presentado en bloques separados, cada uno con sus propios corpus y ejercicios, y solo se han combinado sobre tareas concretas de traducción y enseñanza. En el trabajo profesional las herramientas no se eligen por bloque: se aplican sobre el mismo texto y se combinan según lo que cada una puede y no puede resolver.

## ¿Qué?

Un único texto analizado sucesivamente con las tres familias de herramientas. Cada una opera en un nivel de abstracción distinto sobre el mismo objeto:

<div align=center>

| Herramienta | Nivel de análisis | Pregunta que responde |
|-|-|-|
| Regex | Caracteres y patrones formales | ¿Esta cadena tiene esta forma? |
| PLN (spaCy) | Unidades lingüísticas con función | ¿Qué es este token? ¿A qué se refiere? |
| IA generativa | Discurso y contexto | ¿Qué significa esto en este contexto? |

</div>

No se introduce ningún contenido nuevo.

## ¿Para qué?

Para comprobar qué detecta cada herramienta, qué se le escapa y por qué. Ese contraste es el criterio que permite decidir, ante una tarea real, qué herramienta usar, en qué orden y dónde hace falta revisión humana.

## ¿Cómo?

El texto base es un comunicado de la Comisión Europea sobre el Reglamento de IA (2024). El trabajo se hace en un único notebook:

- [Cierre: un texto, tres herramientas](https://colab.research.google.com/github/mmasias/laet/blob/main/temario/007-cierre/cierre.ipynb)
