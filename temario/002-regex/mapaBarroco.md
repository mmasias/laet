# Mapa

<div align=center>

|UML|BNF| | | |
|:-:|:-:|:-:|:-:|:-:|
|![](/images/modelosUML/regex-taxonomy-simple.svg)|![](/images/regex/regex.png)|![](/images/regex/token.png)|![](/images/regex/unidad.png)|![](/images/regex/metacaracter.png)|
|<sub>[Código fuente](/modelosUML/regex-taxonomy-simple.puml)</sub>|Regex|Token|Unidad|Metacaracter

</div>

## Literales

<div align=center>

|UML|BNF| | | |
|:-:|:-:|-|-|-|
|![](/images/modelosUML/regex-taxonomy-literales.svg)|![](/images/regex/literal.png)|![](/images/regex/alfanumerico.png)|![](/images/regex/metacaracterEscapado.png)|![](/images/regex/espacioEscapado.png)|
|<sub>[Código fuente](/modelosUML/regex-taxonomy-literales.puml)</sub>|Literal|Alfanumérico|Metacaracter escapado|Espacios escapados

</div>

## Clases de caracteres

<div align=center>

|UML|BNF| | | | |
|:-:|:-:|:-:|:-:|:-:|:-:|
|![](/images/modelosUML/regex-taxonomy-clases.svg)|![](/images/regex/clase.png)|![](/images/regex/predefinida.png)|![](/images/regex/negada.png)|![](/images/regex/personalizada.png)|![](/images/regex/rango.png)|
|<sub>[Código fuente](/modelosUML/regex-taxonomy-clases.puml)</sub>|Clase|Predefinida|Negada|Personalizada|Rango

</div>

## Cuantificadores

<div align=center>

|UML|BNF| | | |
|:-:|:-:|:-:|:-:|:-:|
|![](/images/modelosUML/regex-taxonomy-cuantificadores.svg)|![](/images/regex/cuantificador.png)|![](/images/regex/baseCuantificador.png)|![](/images/regex/modificadorCuantificador.png)|![](/images/regex/numero.png)|
|<sub>[Código fuente](/modelosUML/regex-taxonomy-cuantificadores.puml)</sub>|Cuantificador|Base|Modificador|Número

</div>

## Anclas

<div align=center>

|UML|BNF| | |
|:-:|:-:|:-:|:-:|
|![](/images/modelosUML/regex-taxonomy-anclas.svg)|![](/images/regex/ancla.png)|![](/images/regex/posicion.png)|![](/images/regex/limite.png)|
|<sub>[Código fuente](/modelosUML/regex-taxonomy-anclas.puml)</sub>|Ancla|Posición|Límite

</div>

## Grupos y alternancia

<div align=center>

|UML|BNF| | | | |
|:-:|:-:|:-:|:-:|:-:|:-:|
|![](/images/modelosUML/regex-taxonomy-grupos.svg)|![](/images/regex/grupo.png)|![](/images/regex/captura.png)|![](/images/regex/noCaptura.png)|![](/images/regex/alternancia.png)|![](/images/regex/referencia.png)|
|<sub>[Código fuente](/modelosUML/regex-taxonomy-grupos.puml)</sub>|Grupo|Captura|No captura|Alternancia|Referencia

</div>

## Lookaround

<div align=center>

|UML|BNF| | |
|:-:|:-:|:-:|:-:|
|![](/images/modelosUML/regex-taxonomy-lookaround.svg)|![](/images/regex/lookaround.png)|![](/images/regex/lookahead.png)|![](/images/regex/lookbehind.png)|
|<sub>[Código fuente](/modelosUML/regex-taxonomy-lookaround.puml)</sub>|Lookaround|Lookahead|Lookbehind

</div>

## Flags

<div align=center>

|UML|BNF|
|:-:|:-:|
|![](/images/modelosUML/regex-taxonomy-flags.svg)|![](/images/regex/flag.png)|
|<sub>[Código fuente](/modelosUML/regex-taxonomy-flags.puml)</sub>|Flag

</div>

## Gramática formal (BNF)

> Verlo en vivo en el [Railroad Diagram Generator](https://www.bottlecaps.de/rr/ui)

```bnf
regex               ::= token+

token               ::= unidad cuantificador?

unidad              ::= literal | metacaracter

literal             ::= alfanumerico | metacaracter_escapado | espacio_escapado
alfanumerico        ::= [a-zA-Z0-9]
metacaracter_escapado ::= '\.' | '\*' | '\+' | '\?' | '\(' | '\)'
espacio_escapado    ::= '\t' | '\n' | '\r'

metacaracter        ::= clase | ancla | grupo | lookaround | flag

clase               ::= comodin | predefinida | negada | personalizada
comodin             ::= '.'
predefinida         ::= '\d' | '\w' | '\s'
negada              ::= '\D' | '\W' | '\S'
personalizada       ::= '[' '^'? rango+ ']'
rango               ::= alfanumerico '-' alfanumerico | alfanumerico

cuantificador       ::= base_cuant modificador_cuant?
base_cuant          ::= '*' | '+' | '?' | '{' numero ( ',' numero? )? '}'
modificador_cuant   ::= '?' | '+'
/* '?' → lazy,  '+' → posesivo,  ausente → greedy */

ancla               ::= posicion | limite
posicion            ::= '^' | '$' | '\A' | '\Z'
limite              ::= '\b' | '\B'

grupo               ::= captura | no_captura | alternancia | referencia
captura             ::= '(' regex ')'
no_captura          ::= '(?:' regex ')'
alternancia         ::= regex '|' regex
referencia          ::= '\' numero

lookaround          ::= lookahead | lookbehind
lookahead           ::= '(?=' regex ')' | '(?!' regex ')'
lookbehind          ::= '(?<=' regex ')' | '(?<!' regex ')'

flag                ::= 'i' | 'g' | 'm' | 's'

numero              ::= [0-9]+
```
