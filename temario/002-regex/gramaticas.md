# Gramáticas formales

## ¿Por qué?

Las expresiones regulares nacieron en 1956 en el mismo momento en que Chomsky clasificaba los lenguajes por la complejidad de sus reglas. Regex ocupa el nivel más bajo de esa clasificación. Conocer los niveles superiores explica dos cosas: por qué algunas tareas no se pueden resolver con un patrón por bien escrito que esté, y por qué la lingüística y la informática comparten desde entonces la misma notación para describir lenguajes.

## ¿Qué?

Una **gramática formal** es un conjunto finito de reglas de sustitución que genera todas las oraciones válidas de un lenguaje y ninguna de las inválidas. Cada regla dice cómo se reescribe un símbolo en otros:

```bnf
oracion ::= sn sv
sn      ::= det n
sv      ::= v sn
det     ::= "el" | "la"
n       ::= "lingüista" | "corpus"
v       ::= "analiza" | "construye"
```

Partiendo de `oracion` y aplicando reglas hasta que solo quedan palabras se obtiene una **derivación**:

```
oracion -> sn sv -> det n sv -> el n sv -> el lingüista sv -> el lingüista v sn -> el lingüista analiza sn -> el lingüista analiza el corpus
```

La notación usada es **BNF** (*Backus-Naur Form*, 1960): una regla por línea, `::=` para "se reescribe como", `|` para la alternativa y comillas para las palabras literales. Su variante extendida, EBNF, añade `?`, `*` y `+` con el mismo significado que en regex.

### La jerarquía de Chomsky

<div align=center>

| Tipo | Lenguajes | Qué pueden describir | Notación / máquina |
|-|-|-|-|
| 3 | Regulares | Secuencias sin memoria: lo que viene depende solo de lo inmediato | Expresiones regulares |
| 2 | Libres de contexto | Estructuras anidadas: paréntesis, subordinadas, etiquetas que se abren y se cierran | BNF |
| 1 | Dependientes de contexto | Reglas que dependen de lo que rodea al símbolo, como la concordancia a distancia | Gramáticas dependientes de contexto |
| 0 | Recursivamente enumerables | Cualquier lenguaje que una máquina pueda reconocer | Máquina de Turing |

</div>

Cada nivel contiene al anterior: todo lo que describe una regex se puede describir en BNF, pero no al revés.

## ¿Para qué?

**Para saber dónde acaba regex.** Las oraciones con subordinadas incrustadas en el centro tienen una forma que regex no puede verificar:

```
El gato maulló.
El gato que el perro perseguía maulló.
El gato que el perro que el niño acariciaba perseguía maulló.
```

Cada `que` abre una relación que un verbo posterior debe cerrar, en orden inverso. Comprobar que hay tantos verbos como `que` exige contar sin límite, y una expresión regular no tiene memoria para contar. En BNF basta una regla que se llama a sí misma:

```bnf
sn ::= det n | det n "que" sn v
```

Es el mismo motivo por el que regex no sirve para procesar HTML o XML de forma fiable: las etiquetas se anidan.

**Para leer documentación técnica.** Las especificaciones de formatos (fechas ISO, direcciones de correo, lenguajes de marcado) se publican en BNF. Leerlas permite saber exactamente qué es válido sin depender de ejemplos.

**Para describir el propio regex.** La sintaxis de las expresiones regulares es a su vez un lenguaje y tiene su gramática. Los [diagramas del mapa](mapaBarroco.md) (`regex`, `token`, `unidad`, `metacaracter`...) son esa gramática dibujada: un lenguaje formal descrito con otro.

## ¿Cómo?

Herramienta: [Railroad Diagram Generator](https://bottlecaps.de/rr/ui). Se pega una gramática en EBNF (pestaña *Edit Grammar*) y se obtiene su diagrama (pestaña *View Diagram*). Cada camino que recorre el diagrama de izquierda a derecha es una construcción válida.

Proceso de trabajo:

1. Reunir ejemplos reales de la construcción que se quiere describir, válidos y no válidos.
1. Identificar las piezas que se repiten y darles nombre (`det`, `n`, `dia`, `mes`...).
1. Escribir una regla por pieza, de la más general a la más concreta.
1. Derivar a mano dos o tres ejemplos válidos para comprobar que la gramática los genera.
1. Buscar un ejemplo inválido que la gramática también genere. Si existe, la gramática es demasiado permisiva.

Ejemplo: fechas escritas en texto, como *12 de marzo de 2024* o *3 de abril*.

```bnf
fecha ::= dia "de" mes ( "de" anio )?
dia   ::= digito digito?
mes   ::= "enero" | "febrero" | "marzo" | "abril" | "mayo" | "junio" | "julio" | "agosto" | "septiembre" | "octubre" | "noviembre" | "diciembre"
anio  ::= digito digito digito digito
digito ::= "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9"
```

Esta gramática no se llama a sí misma en ninguna regla, así que describe un lenguaje regular: equivale a `\d{1,2} de (enero|febrero|...|diciembre)( de \d{4})?`. Admite también `99 de marzo`; restringir los días válidos es posible, pero alarga mucho la regla `dia`. Decidir si esa restricción merece la pena es parte del diseño.

Criterios de calidad:

| Hacer | Evitar |
|-|-|
| Nombres de regla que un lingüista entienda (`sn`, `sv`, `mes`) | Nombres opacos (`r1`, `x`) |
| Probar con ejemplos inválidos, no solo válidos | Dar la gramática por buena porque genera los ejemplos de partida |
| Recursión solo donde la estructura se anida de verdad | Recursión para expresar una simple repetición, que EBNF resuelve con `*` |

Referencia ampliada, con más ejemplos: [BNF / EBNF](../999-otrosTemas/ulxs/bnf.md).
