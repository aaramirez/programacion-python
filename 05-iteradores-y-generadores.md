---
titulo: "Iteradores y generadores"
curso: "Programación en Python"
posicion: "Capítulo 05 de 11"
url: https://aaramirez.github.io/programacion-python/05-iteradores-y-generadores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Iteradores y generadores

*Hasta ahora tus gastos cabían en una lista, y recorrerla con un for era lo único que importaba. Pero el registro crece: un año de gastos, o el archivo que exporta tu banco, ya no se quiere cargar entero para sumar una columna. Este capítulo abre el for para ver qué hace por dentro (iter, next y StopIteration) y enseña a escribir funciones con yield que producen los valores de a uno, sin guardarlos todos. Terminas leyendo, filtrando y sumando los gastos con una cadena de generadores, y midiendo cuánta memoria te ahorra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-python/05-iteradores-y-generadores.html.

Hay un detalle del `for` que pasa desapercibido: nunca le dijiste cuántos elementos tenía la lista, y aun así supo cuándo parar. Tampoco le importa si recorre una lista, un diccionario, un texto o un archivo. Eso es posible porque todos esos objetos hablan el mismo idioma, un acuerdo que Python llama **protocolo de iteración** (*iteration protocol*). En este capítulo lo aprendes, y con él una herramienta propia de Python que resuelve un problema real del registro de gastos: procesar muchos datos sin tenerlos todos en memoria a la vez.

El ejemplo sigue siendo tu registro. Los gastos son diccionarios, como en el [capítulo 4](https://aaramirez.github.io/programacion-python/04-diccionarios-y-conjuntos.html), y los montos de diciembre, la lista de cinco números del [capítulo 1](https://aaramirez.github.io/programacion-python/01-por-que-python.html). Si quieres ver el `for` y las listas en general, están en [Fundamentos de programación](https://aaramirez.github.io/fundamentos-programacion/05-bucles.html); aquí se ve lo que Python hace debajo.

## Iterable e iterador: `iter`, `next` y `StopIteration`

Se llama **iterable** (*iterable*) a todo objeto que se puede recorrer con un `for`: una lista, una tupla, un conjunto, un diccionario, un texto, el resultado de `range(…)`. Un iterable sabe entregar un **iterador** (*iterator*), un objeto aparte que se encarga de recorrerlo y de recordar por dónde va.

> **Imagínalo así.** Un libro de cuentas y un marcapáginas. El libro (el iterable) tiene todas las hojas y no cambia mientras lo lees. El marcapáginas (el iterador) es lo que sabe en qué hoja vas: cada vez que pasas de hoja, se mueve un lugar. Puedes tener dos marcapáginas en el mismo libro, cada uno en su hoja, y no se estorban. Y cuando el marcapáginas llega al final del libro, no hay hoja siguiente que entregar.

Python tiene dos funciones para este acuerdo. `iter(x)` le pide a un iterable su iterador. `next(it)` le pide al iterador el siguiente valor. El programa `01_iter_y_next.py` los usa a mano con los montos de diciembre:

```
gastos = [45.10, 6.40, 14.20, 18.50, 3.20]
iterador = iter(gastos)
print(type(gastos).__name__, "->", type(iterador).__name__)
print(next(iterador))
print(next(iterador))
```

```
list -> list_iterator
45.1
6.4
```

La lista y su iterador son dos objetos distintos: el primero guarda los datos; el segundo, un cursor. Cada `next` devuelve el valor que está a la derecha del cursor y lo mueve un lugar. La lista no cambia.

*Diagrama: **Una lista y su iterador.** Cinco filas muestran la lista de los cinco montos de diciembre, siempre igual, y una línea vertical que es el cursor del iterador. Tras `iter(gastos)`, el cursor está antes del primero y nada se entregó. Cada `next` devuelve el valor de la derecha del cursor y lo mueve una caja: 45.1, después 6.4. Tres `next` más entregan 14.2, 18.5 y 3.2, y el cursor queda al final. El sexto `next` no tiene qué devolver: las cajas se ven punteadas y a la derecha dice `StopIteration`.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/05-iteradores-y-generadores.html#05-diagrama-1))

¿Qué pasa cuando se acaban los valores? El iterador avisa lanzando una **excepción** (*exception*, un error que interrumpe el programa) llamada `StopIteration` («detén la iteración»). Es un aviso, no una falla: es la forma en que un iterador dice «ya no hay más». El programa `02_se_acaba.py` pide un sexto valor a propósito:

```
45.1
6.4
14.2
18.5
3.2
Pido el sexto:
Traceback (most recent call last):
  File "…\cap05_iteradores_y_generadores\02_se_acaba.py", line 8, in <module>
    print(next(iterador))
          ^^^^^^^^^^^^^^
StopIteration
```

(La ruta del archivo va acortada con `…`; en tu terminal aparece completa, y la forma exacta de las marcas `^` cambia un poco de una versión de Python a otra.) Cómo se lee un traceback está en [Fundamentos de programación](https://aaramirez.github.io/fundamentos-programacion/12-errores.html), y cómo se atrapa una excepción, en el [capítulo 10](https://aaramirez.github.io/programacion-python/10-excepciones.html). Por ahora basta una salida sin excepciones: `next(it, valor)` devuelve ese valor en lugar de lanzar `StopIteration`.

```
print(next(iterador, "no quedan más"))
print(iter(iterador) is iterador)
print(iter(gastos) is gastos)
```

```
no quedan más
True
False
```

Las dos últimas líneas muestran una regla del acuerdo: **un iterador también es iterable**, y su `iter` se devuelve a sí mismo. Una lista, en cambio, entrega un iterador nuevo cada vez: por eso puedes recorrerla muchas veces. Pronto verás por qué esa diferencia importa.

## Qué hace `for` por dentro

Con `iter` y `next` ya puedes escribir un `for` sin usar `for`. Esto es lo que Python hace cuando lees `for monto in gastos:`:

1. Pide el iterador: `iterador = iter(gastos)`, una sola vez, al empezar.
2. Pide un valor con `next(iterador)`.
3. Si llegó un valor, lo pone en `monto`, ejecuta el cuerpo del bucle y vuelve al paso 2.
4. Si `next` lanza `StopIteration`, termina el bucle y el programa sigue.

*Diagrama: **El flujo de `for monto in gastos` por dentro.** A la izquierda, las cajas en orden: el `for`, `iterador = iter(gastos)` (una sola vez), `valor = next(iterador)` y un rombo que pregunta si devolvió un valor. Por el sí, `monto` toma el valor, se ejecuta el cuerpo y una flecha vuelve a pedir el siguiente. Si `next` lanza `StopIteration`, el `for` termina. A la derecha, el mismo recorrido escrito a mano con un `while` y una marca propia, y una nota: sirve para todo lo iterable.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/05-iteradores-y-generadores.html#05-diagrama-2))

El programa `03_for_por_dentro.py` hace las dos versiones y llega al mismo total, 87,4 USD. La de la mano usa `next(iterador, FIN)` con una marca propia, `FIN = object()` (un objeto único, que ningún gasto real puede igualar), para evitar el `try`:

```
FIN = object()
total = 0
iterador = iter(gastos)
monto = next(iterador, FIN)
while monto is not FIN:
    total = total + monto
    monto = next(iterador, FIN)
```

Esto explica por qué el `for` de Python funciona igual sobre cosas tan distintas. Un `for` no pregunta qué eres: pregunta si sabes entregar un iterador. Los diccionarios entregan sus claves, los textos sus letras, un archivo abierto sus líneas (lo verás en el [capítulo 9](https://aaramirez.github.io/programacion-python/09-archivos.html)), y todo lo que tú escribas con el protocolo, también.

Hay dos nombres técnicos que conviene conocer, porque salen en los mensajes de error y en la documentación. Un objeto es **iterable** si tiene un método `__iter__`, que devuelve un iterador. Un objeto es **iterador** si además tiene un método `__next__`, el que `next()` llama, y su `__iter__` se devuelve a sí mismo. Escribir esos métodos a mano es una forma de hacer tu propio tipo recorrible; el [capítulo 6](https://aaramirez.github.io/programacion-python/06-clases-y-objetos.html) lo hace con `__iter__` en una clase. Para la mayoría de los casos hay una forma mucho más corta, y es el tema de la sección siguiente.

## Generadores con `yield`: una función que se pausa y continúa

Escribir un iterador a mano es largo: una clase, un `__iter__`, un `__next__`, una variable para recordar la posición. Python ofrece un atajo que hace todo eso por ti: poner la palabra `yield` («rendir», «entregar») dentro de una función. Una función con `yield` es una **función generadora** (*generator function*), y lo que devuelve al llamarla es un **generador** (*generator*): un iterador que escribiste como si fuera una función. Se agregó a Python en 2001, y cada cambio del lenguaje se discute en un documento llamado **PEP** (*Python Enhancement Proposal*, propuesta de mejora de Python); el de los generadores es el PEP 255.

> **Imagínalo así.** Una dispensadora de boletos numerados en una oficina. No imprime los mil boletos de golpe: cada vez que alguien aprieta el botón, entrega el siguiente y se queda esperando, sabiendo cuál era el último. Un generador es esa dispensadora: entrega un valor, se pausa en el mismo lugar con todo lo que sabía, y continúa desde ahí cuando le piden el siguiente.

El programa `04_generador.py` tiene un generador con mensajes, para ver cuándo se ejecuta cada parte:

```
def montos_de_diciembre():
    print("  (arranca)")
    yield 45.10
    print("  (sigue)")
    yield 6.40
    print("  (sigue)")
    yield 14.20
    print("  (termina)")
```

Llamarla no ejecuta nada. Cada `next` la hace correr hasta el siguiente `yield`, y ahí se detiene. Esto es lo que imprime el programa, que además termina con un `for` sobre lo que queda:

```
Creado el generador. ¿Se ejecutó algo?
generator
Pido el primero:
  (arranca)
45.1
Pido el segundo:
  (sigue)
6.4
Ahora recorro lo que queda con for:
  (sigue)
14.2
  (termina)
```

Mira el orden. «Creado el generador» sale sin ningún `(arranca)`: crear el generador no corre su cuerpo. El primer `next` imprime `(arranca)` y entrega 45,1: corrió hasta el primer `yield` y se pausó. El segundo continúa **desde donde se había quedado**, imprime `(sigue)` y entrega 6,4. Y cuando la función llega a su último renglón sin otro `yield`, el generador termina y lanza `StopIteration`, el aviso que el `for` atrapa para cerrar el bucle sin ruido.

*Diagrama: **Un generador se pausa en cada `yield`.** Diagrama de secuencia con dos participantes: tu programa y el generador `g`. Primero `g = montos_de_diciembre()` crea el generador sin ejecutar ninguna línea. El primer `next(g)` corre hasta el primer `yield`, imprime «arranca», entrega 45.1 y queda en pausa. El segundo `next(g)` sigue después de ese `yield`, imprime «sigue», entrega 6.4 y se pausa otra vez. Un `next` cuando ya no hay más `yield` hace que la función llegue al final y el generador lance `StopIteration`.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/05-iteradores-y-generadores.html#05-diagrama-3))

Lo que hace especial a un generador es que **recuerda su estado**: sus variables locales siguen vivas entre un `yield` y el siguiente. Una función normal, cuando devuelve algo con `return`, olvida todo. El programa `05_generador_con_estado.py` aprovecha eso para entregar el total acumulado del mes, sin guardar ninguna lista:

```
def acumulado(montos):
    total = 0
    for monto in montos:
        total = total + monto
        yield round(total, 2)

for parcial in acumulado([45.10, 6.40, 14.20, 18.50, 3.20]):
    print(parcial)
```

```
45.1
51.5
65.7
84.2
87.4
```

`total` empieza en 0 una sola vez, porque la función no vuelve a empezar: continúa. Hay dos `for` en juego: el de afuera pide valores al generador, y el de adentro, escrito dentro de la función, recorre `montos`. Entre los dos conversan de a un valor.

> **Laboratorio interactivo: Generador en cámara lenta: pide el siguiente valor y mira dónde se pausa la función y qué recuerda**
>
> Tres programas con un generador, ejecutados paso a paso con Python de verdad. La flecha marca la línea que se va a ejecutar. Debajo, tres fichas dicen quién tiene el control (tu programa o el generador), cuántos valores se han entregado y qué variables recuerda el generador mientras está pausado. «Ir al siguiente yield» salta de punto de pausa en punto de pausa. En el tercer programa, el último `next` pide un valor que no existe: mira cómo termina.
>
> Elige un programa y pulsa «Ejecutar paso a paso».
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/05-iteradores-y-generadores.html#05-lab-1

### Práctica (en el navegador): Pide valores a un generador hasta que se le acaben

Vas a usar el laboratorio «Generador en cámara lenta», en esta misma página.

1. Elige «El total acumulado», pulsa «Ejecutar paso a paso» y avanza con «Ir al siguiente yield» hasta que el generador haya entregado 51,5. Mira la ficha «Lo que recuerda el generador».
2. Pulsa «Siguiente ▶» unas cuantas veces, sin saltar, y observa cuándo cambia la ficha «Quién tiene el control».
3. Pulsa «Editar el código» y cambia la lista `[45.10, 6.40, 14.20]` por `[]`. Vuelve a ejecutar paso a paso.

**Qué observar:** en el paso 1, la ficha dice que el generador recuerda `montos`, `total = 51.5` y `monto = 6.4`, aunque nadie lo está ejecutando: sus variables siguen ahí mientras está pausado. En el paso 2, el control pasa al generador cuando se ejecuta `next(g)` y vuelve a tu programa en cada `yield`. En el paso 3, el primer `next` termina con `StopIteration`: el `for` de adentro no tuvo ni un monto, la función llegó a su final sin pasar por ningún `yield`, y por eso no entregó nada.

Un generador, por último, se parece a una función pero no es una: llamarlo no da el resultado, da el objeto que sabe producirlo. Si lo imprimes sin recorrerlo, ves solo `<generator object … at 0x…>`. Para ver todo lo que entrega, se recorre con un `for`, o se le pide a `list()` que lo junte, y entonces sí se paga la memoria de la lista.

### En otros lenguajes

JavaScript tiene la misma idea, con la palabra `yield` dentro de una `function*` (función generadora). La diferencia es que `next()` devuelve un objeto con el valor y una marca `done` en lugar de lanzar una excepción al final:

```
function* montos() {
  yield 45.10;
  yield 6.40;
}
const g = montos();
console.log(g.next());   // { value: 45.1, done: false }
console.log(g.next());   // { value: 6.4, done: false }
console.log(g.next());   // { value: undefined, done: true }
```

Los generadores de JavaScript se ven con más detalle en el curso de [JavaScript](https://aaramirez.github.io/javascript/temario.html).

## Expresiones generadoras: la comprensión perezosa (*lazy*)

En el [capítulo 3](https://aaramirez.github.io/programacion-python/03-listas-y-tuplas.html) viste las comprensiones de lista: `[m * 2 for m in montos]` arma una lista completa, de una vez. Si cambias los corchetes por paréntesis, `(m * 2 for m in montos)`, obtienes una **expresión generadora** (*generator expression*): la misma receta, pero que calcula cada valor solo cuando se lo piden. Se dice que es **perezosa** (*lazy*), porque no trabaja por adelantado. Lo contrario, hacer todo de una vez, se llama **estricto** o *eager*; las dos formas de evaluar se estudian en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html).

```
montos = [45.10, 6.40, 14.20, 18.50, 3.20]
lista = [m * 2 for m in montos]
generador = (m * 2 for m in montos)
print(lista)
print(generador)
print(sum(generador))
print(sum(generador))
```

```
[90.2, 12.8, 28.4, 37.0, 6.4]
<generator object <genexpr> at 0x00000180821B36B0>
174.8
0
```

(La dirección `0x…` cambia en cada corrida.) La lista muestra sus valores; el generador muestra solo que existe. `sum(generador)` lo recorre y da 174,8. La segunda vez da **0**: el generador ya se gastó. Un generador se recorre **una sola vez**, igual que un marcapáginas que llegó al final del libro: para volver a leer hay que pedir otro.

Cuando una expresión generadora es el único argumento de una función, se pueden omitir los paréntesis de la expresión. Por eso se escribe `max(m for m in montos)` y `sum(g["monto"] for g in gastos)`, sin dobles paréntesis. El programa `06_expresion_generadora.py` también mide el tamaño de los dos objetos con `sys.getsizeof`, para un millón de números. En esta máquina, con Python 3.12, la lista pesa 8.448.728 bytes y el generador, 192. El valor exacto cambia con la versión, pero la proporción no: el generador pesa lo mismo con diez elementos que con un millón, porque no guarda los elementos, solo la receta y dónde va.

## Cadenas de generadores: leer, filtrar y sumar sin listas intermedias

Aquí empieza lo que hace valiosos a los generadores. Un generador puede **recibir otro generador** como entrada. Si lo haces con varios en fila, armas una **tubería** (*pipeline*): cada etapa hace una sola cosa y le pasa los gastos a la siguiente, de a uno.

> **Imagínalo así.** Una fila de personas pasándose cubetas de agua en lugar de que cada una espere a tener todas las cubetas llenas antes de pasarlas. La primera llena una y la pasa; la segunda la recibe, la pasa; cuando la última vacía la primera, la primera ya está llenando otra. En ningún momento hay más de unas pocas cubetas en el camino, sin importar si el pozo tiene diez cubetas o diez mil.

El programa `07_cadena_de_generadores.py` arma la tubería del registro con cuatro etapas. Los gastos siguen siendo diccionarios, como en el capítulo 4. El texto del **CSV** (*comma-separated values*, valores separados por comas, un archivo de texto con una línea por fila) está dentro del programa como una cadena, con las doce filas del registro; cuando aprendas a abrir archivos, en el [capítulo 9](https://aaramirez.github.io/programacion-python/09-archivos.html), el origen será un archivo y el resto de la tubería no cambiará.

```
def leer_lineas(texto):
    for linea in texto.splitlines()[1:]:   # salta el encabezado
        yield linea

def convertir(lineas):
    for linea in lineas:
        fecha, descripcion, categoria, monto = linea.split(",")
        yield {"fecha": fecha, "descripcion": descripcion,
               "categoria": categoria, "monto": float(monto)}

def del_mes(gastos, mes):
    for g in gastos:
        if g["fecha"].startswith(mes):
            yield g

def montos(gastos):
    for g in gastos:
        yield g["monto"]
```

Cada una es un generador de tres líneas. Para usarlas se anidan, de la fuente al final, y la última se le entrega a `sum`:

```
gastos = convertir(leer_lineas(TEXTO))
diciembre = del_mes(gastos, "2026-12")
print(round(sum(montos(diciembre)), 2))
```

```
87.4
```

Ese 87,4 es la suma de los cinco gastos de diciembre, y no se creó ninguna lista en el camino. Cuando `sum` pide el primer valor, `montos` le pide un gasto a `del_mes`, este le pide uno a `convertir`, y este una línea a `leer_lineas`. Un gasto de noviembre se lee, se convierte, no pasa el filtro y se descarta; el siguiente se pide enseguida. Mira el orden en la figura.

*Diagrama: **Con listas intermedias y con generadores.** Arriba, la misma tarea hecha con listas: `leer`, `convertir`, `filtrar` y `sumar`, y entre cada etapa una lista completa en memoria (12 líneas, 12 diccionarios, 5 gastos de diciembre) hasta llegar a 87.4. Abajo, las mismas cuatro etapas como generadores: el que suma pide un valor, `filtrar` le pide uno a `convertir` y este una línea a `leer`; flechas llenas llevan el valor hacia adelante y flechas punteadas llevan el pedido hacia atrás. Cada gasto recorre la tubería de punta a punta antes de que se pida el siguiente.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/05-iteradores-y-generadores.html#05-diagrama-4))

Las mismas etapas se pueden escribir con expresiones generadoras en una línea cada una. Es la forma más corta cuando cada etapa es una comprensión:

```
filas = (linea.split(",") for linea in TEXTO.splitlines()[1:])
comida = (float(f[3]) for f in filas if f[2] == "comida")
print(round(sum(comida), 2))
```

```
129.25
```

Es el total de los cuatro gastos de comida del registro (129,25 USD), con la misma tubería de dos etapas. Funciones generadoras o expresiones: las funciones se usan cuando la etapa necesita varias líneas o variables que recordar; las expresiones, cuando cabe en una línea.

El registro final del curso usa exactamente esta idea. En `registro/almacen.py` del proyecto `gastos`, `leer_gastos` es un generador que produce cada gasto del archivo de a uno, y en `registro/reportes.py`, `del_mes` devuelve una expresión generadora. Los reportes del [capítulo 11](https://aaramirez.github.io/programacion-python/11-proyecto-final.html) los encadenan igual que acabas de hacer.

### Práctica (en la terminal): Corre la tubería y rómpela a propósito

Necesitas el proyecto `gastos` (descarga [gastos.zip](https://aaramirez.github.io/programacion-python/gastos.zip), descomprímelo y abre una terminal en la carpeta `gastos`) y Python 3.11 o más nuevo (si todavía no lo tienes, el [capítulo 8](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html) explica cómo instalarlo; hasta entonces puedes usar el editor de la página).

```
# Windows
py cap05_iteradores_y_generadores/04_generador.py
py cap05_iteradores_y_generadores/07_cadena_de_generadores.py
py cap05_iteradores_y_generadores/11_leer_archivo.py

# macOS y Linux
python3 cap05_iteradores_y_generadores/04_generador.py
python3 cap05_iteradores_y_generadores/07_cadena_de_generadores.py
python3 cap05_iteradores_y_generadores/11_leer_archivo.py
```

1. Después de correr los tres, abre `07_cadena_de_generadores.py` en tu editor y cambia `"2026-12"` por `"2026-11"`. Corre el segundo otra vez.
2. En `11_leer_archivo.py`, cambia el filtro del mes por uno que no exista, como `"2027-01"`, y corre el tercero.

Una aclaración: `11_leer_archivo.py` usa `open` y `csv` para leer `datos/gastos.csv`, dos cosas que se explican en el [capítulo 9](https://aaramirez.github.io/programacion-python/09-archivos.html). Por ahora basta saber que `leer_gastos` es el mismo generador de antes, solo que ahora saca las filas de un archivo.

**Qué observar:** `04_generador.py` imprime los mensajes del generador intercalados con los valores, y el orden muestra que el cuerpo de la función corre de a un tramo por cada `next`. `07_cadena_de_generadores.py` imprime `87.4` y `129.25`; con noviembre, la primera suma cambia a `188.59`, el total de ese mes (188,59 USD), y la de comida no cambia, porque no usa el filtro del mes. `11_leer_archivo.py` imprime `generator` (el tipo del objeto que devuelve `leer_gastos`) y `87.4`; con un mes sin gastos, la suma es `0`: un generador que no produce nada no es un error, es una secuencia vacía.

## `itertools`: `islice`, `chain`, `groupby` y compañía

Python trae una caja de herramientas para trabajar con iteradores: el módulo **`itertools`**, de la biblioteca estándar (el [capítulo 7](https://aaramirez.github.io/programacion-python/07-modulos-y-paquetes.html) explica qué es un módulo y cómo se importa). Todas sus funciones devuelven iteradores perezosos, así que se encadenan con los generadores que ya escribiste. Estas son las que más se usan con el registro:

| Función | Qué hace | Ejemplo con los gastos |
|---|---|---|
| `islice(it, n)` | Solo los primeros `n` valores de cualquier iterable, también de un generador sin fin | Los tres primeros gastos del archivo |
| `chain(a, b)` | Recorre varios iterables como si fuera uno solo, sin copiarlos | Los gastos de noviembre y los de diciembre juntos |
| `count(1)` | Una sucesión infinita: 1, 2, 3… | Numerar los gastos |
| `groupby(it, key)` | Junta los elementos **consecutivos** con la misma clave | Los gastos de cada mes |

El programa `08_itertools.py` las usa con los montos y los gastos del registro:

```
from itertools import chain, count, groupby, islice

montos = [42.30, 25.00, 31.75, 8.90, 12.00, 38.65]
print(list(islice(montos, 3)))
print(list(chain([42.30, 25.00, 31.75], [45.10, 6.40])))
print(list(islice(count(1), 5)))
```

```
[42.3, 25.0, 31.75]
[42.3, 25.0, 31.75, 45.1, 6.4]
[1, 2, 3, 4, 5]
```

`count(1)` no termina nunca, y por eso `islice` es útil: le pone un tope a una sucesión sin fin. Eso solo es posible porque `count` es perezoso; con una lista infinita, el programa se quedaría sin memoria.

`groupby` tiene una condición que sorprende la primera vez: **agrupa elementos que están seguidos**, no todos los que tienen la misma clave. Con los gastos en orden de fecha, agrupar por mes funciona, porque los de un mismo mes ya están juntos:

```
for mes, grupo in groupby(gastos, key=lambda g: g["fecha"][:7]):
    print(mes, round(sum(g["monto"] for g in grupo), 2))
```

```
2026-11 80.95
2026-12 54.7
```

(Son los cinco gastos de ejemplo del programa, no los doce.) En cambio, agrupar por categoría sin ordenar da `comida 3`, `transporte 1` y de nuevo `comida 1`: la última comida quedó separada de las otras por un gasto de transporte, y `groupby` la trata como un grupo aparte. La solución es ordenar primero por esa clave, con `sorted(gastos, key=…)`, lo que ya sabes del capítulo 3, o usar un diccionario con `defaultdict`, como en el [capítulo 4](https://aaramirez.github.io/programacion-python/04-diccionarios-y-conjuntos.html), que no depende del orden.

*Diagrama: **Tres herramientas de `itertools`.** `islice(montos, 3)`: seis cajas de montos, de las que solo las tres primeras se entregan. `chain(noviembre, diciembre)`: dos grupos de cajas, de colores distintos, recorridos como una sola fila. `groupby(gastos, clave)`: cinco gastos seguidos, con categorías «comida», «comida», «comida», «transporte», «comida», que forman tres grupos: comida (3), transporte (1) y comida (1). Un aviso abajo recuerda que `groupby` solo junta lo consecutivo y que hay que ordenar antes.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/05-iteradores-y-generadores.html#05-diagrama-6))

El módulo tiene más herramientas, como `takewhile` y `accumulate`, y recetas para dividir en bloques o combinar. La [documentación de `itertools`](https://docs.python.org/es/3/library/itertools.html) las lista todas con su equivalente en Python, y vale la pena leerla una vez: muchas veces lo que estás por escribir a mano ya está hecho.

## Cuándo conviene un generador y cuándo una lista

Los generadores no reemplazan a las listas: resuelven un problema distinto. El programa `09_se_agota.py` muestra la diferencia más importante en cuatro líneas:

```
montos = [45.10, 6.40, 14.20]
como_lista = [m for m in montos]
como_generador = (m for m in montos)
print(sum(como_lista), sum(como_lista))
print(sum(como_generador), sum(como_generador))
```

```
65.7 65.7
65.7 0
```

La lista se puede recorrer las veces que quieras. El generador, una vez. Además, el generador no tiene `len()` ni índices: no puedes preguntar cuántos gastos tiene ni pedir el tercero, porque no existen hasta que los pides. Para eso hay que armar una lista con `list(generador)`, y entonces se paga la memoria.

*Diagrama: **Lista o generador.** Dos columnas. La lista guarda los N elementos a la vez, se recorre las veces que quieras, tiene `len()`, índices y rebanadas, se puede ordenar, invertir y modificar, y se ve completa al depurar. El generador guarda un solo elemento a la vez y dónde va; se recorre una sola vez, no tiene `len()` ni índices, sirve para datos enormes o sin fin y se encadena con otros generadores. Abajo, la regla práctica: generador si los datos se recorren una vez y de largo (sumar, contar, filtrar, escribir); lista si hay que volver a ellos, contarlos u ordenarlos.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/05-iteradores-y-generadores.html#05-diagrama-5))

La ventaja del generador es la memoria. El programa `10_memoria.py` la mide. Simula un millón de gastos con una fórmula (no son datos reales), los suma con una lista y con un generador, y mide con `tracemalloc`, el módulo de la biblioteca estándar que sigue la memoria que reserva Python, cuánta memoria llegó a usar en el punto más alto cada uno. En esta máquina, con Python 3.12, el resultado fue este:

```
total con lista:     45994960.0
total con generador: 45994960.0
memoria pico, lista:        216.4 MB
memoria pico, generador:    0.001 MB
```

Los dos dan el mismo total. La lista llegó a unos 216 MB porque tuvo un millón de diccionarios a la vez; el generador, a un solo gasto por vez, alrededor de 1 KB. Tu cifra será otra, porque depende de la versión de Python y del computador. Por ejemplo, el laboratorio de abajo corre Python 3.14 dentro del navegador y da unos 128 MB para la lista, mientras que la terminal con Python 3.12 da unos 216 MB. Los dos números son correctos: cambian con la versión y con la máquina, y lo que no cambia es la diferencia enorme con el generador.

> **Laboratorio interactivo: Memoria con lista frente a generador: procesa un millón de gastos simulados y compara la memoria usada**
>
> Elige cuántos gastos simulados procesar, de 10.000 a un millón, y pulsa «Medir». El laboratorio ejecuta Python en tu navegador y mide con `tracemalloc` el punto más alto de memoria de dos programas que dan el mismo total: uno junta todos los gastos en una lista y el otro los produce de a uno. Las barras comparan las dos cifras. Con un millón puede tardar varios segundos, porque Python en el navegador es más lento que en tu terminal.
>
> Los gastos se **simulan** con una fórmula (no son datos reales) y se suman de dos maneras. La memoria se mide de verdad con `tracemalloc`, dentro de Python en tu navegador: el número cambia de un computador a otro, la proporción no.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/05-iteradores-y-generadores.html#05-lab-2

Con eso puedes decidir. **Un generador conviene** cuando los datos son muchos o no se sabe cuántos son (un archivo grande, una consulta con miles de filas, una sucesión sin fin), cuando se recorren una sola vez y de largo (sumar, contar, filtrar, escribir en otro archivo), y cuando varias etapas se encadenan. **Una lista conviene** cuando los datos son pocos, cuando hay que recorrerlos varias veces, cuando necesitas `len()`, índices, ordenar o modificar, y cuando vas a depurar y quieres ver todos los valores con un `print`. En caso de duda, empieza con una lista, que es lo más simple, y pasa a un generador cuando midas que la memoria o el tiempo de arranque son un problema. Un generador mal usado, que alguien recorre dos veces sin saberlo, produce errores silenciosos como la segunda suma de 0.

### Práctica (en la terminal): Mide cuánta memoria te ahorra un generador

Con el proyecto `gastos` abierto en una terminal (y Python 3.11 o más nuevo: si todavía no lo tienes, el [capítulo 8](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html) explica cómo instalarlo), corre dos programas. El segundo simula un millón de gastos y tarda unos segundos; no escribe nada en tu computador.

```
# Windows
py cap05_iteradores_y_generadores/09_se_agota.py
py cap05_iteradores_y_generadores/10_memoria.py

# macOS y Linux
python3 cap05_iteradores_y_generadores/09_se_agota.py
python3 cap05_iteradores_y_generadores/10_memoria.py
```

1. Lee las cuatro primeras líneas de la salida del primero y compara las dos sumas del generador.
2. En `10_memoria.py`, cambia `N = 1_000_000` por `N = 100_000` y corre otra vez.

**Qué observar:** en el primero, `generador, segunda vez: 0`: el generador ya se gastó. En el segundo, los dos totales coinciden y la memoria pico de la lista es de cientos de MB mientras la del generador es una fracción de MB. Con 100 000, la memoria de la lista baja a la décima parte, más o menos (en esta máquina, de 216 a 21,6 MB): crece con la cantidad. La del generador no cambia: sigue en una fracción de MB con cualquier cantidad.

> **En la práctica.** **Procesar un archivo que no cabe en memoria.** Los registros de actividad de un servidor, el archivo de movimientos de un banco o la exportación de un sistema pueden pesar varios gigabytes: más que la memoria del computador. Nadie los carga completos. Se leen línea por línea, y cada línea pasa por una tubería que la valida, la convierte, la filtra y la suma. Es exactamente la forma de este capítulo, y la razón por la que un `for linea in archivo` de Python no carga el archivo entero. Las bibliotecas de análisis de datos, como pandas, ofrecen lo mismo con otro nombre: leer un CSV por trozos (el parámetro `chunksize`) y procesar cada trozo antes de pedir el siguiente.

## Lo que te llevas

**Producir los datos a medida que se necesitan, no todos de una vez.** Un **iterable** sabe entregar un **iterador**, el cursor que recuerda por dónde va; `iter()` lo pide, `next()` avanza de a uno y `StopIteration` avisa que se acabó. Un `for` es eso: `iter` una vez y `next` hasta que llega `StopIteration`, y por eso funciona igual con listas, textos, diccionarios y archivos. Un **generador** es la forma corta de escribir un iterador: una función con `yield` que se pausa en cada valor, recuerda sus variables y continúa donde se quedó; llamarla no ejecuta nada. Una **expresión generadora**, con paréntesis, es la comprensión perezosa. Los generadores se encadenan en una tubería que lee, convierte, filtra y suma un gasto a la vez, sin listas intermedias, y `itertools` agrega `islice`, `chain`, `groupby` y más (con `groupby`, ordenar antes). Un generador se recorre una sola vez y no tiene `len()` ni índices: sirve para datos grandes que se recorren de largo, y una lista, para datos que se consultan, cuentan u ordenan. En el capítulo siguiente das el paso de organizar los datos: tus propios tipos, con clases, para que el gasto deje de ser un diccionario sin nombre.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un iterable y un iterador?**
  Respuesta: El iterable guarda los datos y sabe entregar un iterador (con `iter`); el iterador recuerda por dónde va y entrega un valor por cada `next`. Una lista es iterable; su `iter()` es un iterador nuevo cada vez.
- **Un iterador de cinco valores recibe seis `next()` seguidos. ¿Qué pasa en el sexto?**
  Respuesta: Lanza `StopIteration`, el aviso de que no quedan valores. Con `next(it, valor_por_defecto)` se devuelve ese valor en lugar de lanzar la excepción.
- **Escribes `g = montos_de_diciembre()` con un generador que imprime «arranca» al empezar. ¿Se imprime «arranca» en esa línea?**
  Respuesta: No. Llamar a una función generadora crea el generador sin ejecutar su cuerpo; «arranca» sale en el primer `next(g)`.
- **¿Cuánto da la segunda `sum(generador)` sobre un generador que ya se recorrió una vez?**
  Respuesta: Da 0: el generador ya se gastó. Se recorre una sola vez; para volver a recorrerlo hay que crear otro.
- **¿Qué cambia entre `[m * 2 for m in montos]` y `(m * 2 for m in montos)`?**
  Respuesta: La primera arma una lista completa, de una vez; la segunda es una expresión generadora que calcula cada valor solo cuando se lo piden y no guarda los demás.
- **Quieres agrupar los gastos por categoría con `groupby`, pero salen dos grupos «comida». ¿Qué falló y cómo se arregla?**
  Respuesta: `groupby` solo junta elementos consecutivos, y los gastos de comida no estaban seguidos. Se arregla ordenando antes por la misma clave, con `sorted(gastos, key=…)`.
- **¿Cuándo es mejor una lista que un generador?**
  Respuesta: Cuando los datos son pocos, hay que recorrerlos varias veces, o necesitas `len()`, índices, ordenar o modificar.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Escribir un iterador a mano, con una clase que define `__iter__` y `__next__`, es largo. ¿Cómo se ve ese código y por qué casi siempre conviene un generador?
   Pista: busca «Python iterator class __next__» en el tutorial de docs.python.org.
2. ¿Para qué sirve `yield from` y cuándo se agregó a Python?
   Pista: busca «PEP 380 yield from».
3. Un generador también puede recibir valores con `send()`. ¿Qué es una corrutina (*coroutine*) y en qué se parece a un generador?
   Pista: busca «generator send Python coroutine».
4. `sys.getsizeof` dice que una lista de un millón de diccionarios pesa unos 8 MB, y `tracemalloc` mide cientos de MB. ¿Por qué no coinciden?
   Pista: busca «sys.getsizeof shallow size».
5. ¿Qué hace `itertools.tee` y por qué puede gastar tanta memoria como una lista?
   Pista: lee `tee` en la documentación del módulo `itertools`.

## Para saber más

### Para saber más

- [Iteradores y generadores en el tutorial de Python](https://docs.python.org/es/3/tutorial/classes.html#iterators) · las secciones sobre iteradores, generadores y expresiones generadoras, en español
- [El módulo itertools](https://docs.python.org/es/3/library/itertools.html) · todas las herramientas con su descripción y su equivalente en Python, en español
- [PEP 255: generadores simples](https://peps.python.org/pep-0255/) · la propuesta de 2001 que agregó yield a Python, en inglés
- [PEP 289: expresiones generadoras](https://peps.python.org/pep-0289/) · la propuesta que agregó los paréntesis perezosos, en inglés
- [Python Tutor](https://pythontutor.com/) · el visualizador gratuito y sin registro que dibuja la ejecución paso a paso, en inglés
