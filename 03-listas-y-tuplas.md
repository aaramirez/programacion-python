---
titulo: "Listas y tuplas"
curso: "Programación en Python"
posicion: "Capítulo 03 de 11"
url: https://aaramirez.github.io/programacion-python/03-listas-y-tuplas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Listas y tuplas

*En el capítulo 1 tu registro de gastos era una lista de cinco montos y un bucle que los sumaba. Con doce gastos, y con la fecha, la descripción y la categoría de cada uno, esa lista se queda corta. En este capítulo aprendes todo lo que Python te da para guardar muchos valores en orden: leer por posición desde el principio o desde el final, tomar rebanadas, agregar y quitar, recorrer con enumerate y zip, ordenar con una clave, transformar y filtrar en una línea con las comprensiones, y agrupar los cuatro datos de cada gasto en una tupla. Y aprendes la trampa que más sorprende a quien viene de otro lenguaje: dos nombres pueden ser la misma lista.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-python/03-listas-y-tuplas.html.

Este capítulo resuelve el siguiente problema del registro. Hasta ahora, un gasto era solo un monto dentro de la lista `gastos = [45.10, 6.40, 14.20, 18.50, 3.20]`. Pero un gasto de verdad tiene fecha, descripción, categoría y monto, y el registro completo tiene doce. Para guardar bien eso hace falta dominar las dos colecciones ordenadas de Python: la **lista** y la **tupla**. Al terminar tendrás los doce gastos como una lista de tuplas, y sabrás ordenarla, filtrarla y resumirla. Las colecciones en general, qué son y para qué sirven, están en [Fundamentos de programación](https://aaramirez.github.io/fundamentos-programacion/09-colecciones.html); aquí se ve cómo las escribe Python.

## Listas: crear, leer por índice, agregar y quitar

> **Imagínalo así.** Una lista es una fila de casilleros numerados, como los de un vestuario. Cada casillero guarda una cosa. Puedes abrir el casillero 3, cambiar lo que hay adentro, agregar uno nuevo al final de la fila o quitar uno de en medio, y los de la derecha se corren para tapar el hueco. Y puedes contar desde la derecha: el último casillero siempre es «el último», sin importar cuántos haya.

Una **lista** (*list*) es una secuencia ordenada y modificable de valores, que se escribe entre corchetes y separados por comas. Cada valor ocupa una posición, llamada **índice** (*index*), y se cuenta desde 0. Lo propio de Python es que también se cuenta desde el final con **índices negativos**: `-1` es el último, `-2` el penúltimo.

```
gastos = [45.10, 6.40, 14.20, 18.50, 3.20]
print(gastos[0])
print(gastos[-1])
print(gastos[1:4])
print(len(gastos))
```

```
45.1
3.2
[6.4, 14.2, 18.5]
5
```

La tercera línea es una **rebanada** (*slice*), con la misma regla que las del [capítulo 2](https://aaramirez.github.io/programacion-python/02-valores-tipos-y-cadenas.html): `gastos[1:4]` toma las posiciones 1, 2 y 3, sin incluir la 4. Las variantes más comunes son `gastos[:2]` (los dos primeros), `gastos[-2:]` (los dos últimos) y `gastos[::-1]` (la lista al revés). Una rebanada siempre devuelve una **lista nueva** y no da error si te pasas del final: simplemente toma lo que hay.

*Diagrama: **Una lista como fila de cajas.** La lista `gastos` con cinco cajas. Encima, los índices desde el inicio: 0 a 4; debajo, los índices desde el final: -5 a -1. Más abajo, los cortes numerados de 0 a 5, entre las cajas: la rebanada `gastos[1:4]` va del corte 1 al corte 4 y toma `6.40`, `14.20` y `18.50`. Al lado, `len(gastos)` da 5.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/03-listas-y-tuplas.html#03-diagrama-1))

Pedir un índice que no existe sí detiene el programa. Con cinco elementos, `gastos[5]` da `IndexError: list index out of range`. Las rebanadas son tolerantes; los índices sueltos, no.

Para cambiar la lista, Python trae **métodos** (*methods*), funciones que pertenecen a la lista y se llaman con un punto:

```
gastos.append(2.50)      # agrega al final
gastos.insert(0, 9.99)   # agrega en una posición
gastos.remove(9.99)      # quita el primer 9.99 que encuentre
ultimo = gastos.pop()    # quita el último y lo devuelve
del gastos[1]            # quita por posición
```

Cada uno tiene su costumbre. `append` agrega al final, que es lo más barato. `insert(i, x)` mete el valor en la posición `i` y corre todos los de la derecha. `remove(x)` busca **por valor**: si no está, da `ValueError: list.remove(x): x not in list`. `pop()` quita el último y te lo devuelve, y `pop(i)` quita el de la posición `i`. `del gastos[i]` borra por posición sin devolver nada. Y para preguntar si algo está en la lista, `6.40 in gastos` da `True`. El programa `01_lista_de_montos.py` junta todo esto, y el laboratorio te deja probarlo con las cajas a la vista.

> **Laboratorio interactivo: Una lista como fila de cajas: agrega, quita y ordena, y mira cómo se mueven los índices**
>
> Arriba, la lista `gastos` como una fila de cajas, con sus índices positivos encima y los negativos debajo. Escribe un valor y una posición, y pulsa una operación: `append`, `insert`, `pop`, `remove`, `del`, `sort` o `reverse`. Verás cómo se corren los de la derecha, la línea de Python equivalente y los errores que da Python cuando la posición o el valor no existen. «Ver gastos[a:b]» marca la rebanada con los números que escribas, también negativos. Más abajo, un editor con un programa para cambiar y ejecutar en Python de verdad.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/03-listas-y-tuplas.html#03-lab-1

Las listas se pueden juntar con `+` (`gastos + [1.0]` da una lista nueva) y repetir con `*` (`[0] * 3` da `[0, 0, 0]`), y `gastos.extend([1, 2])` agrega varios al final de la misma lista. Una lista de Python puede mezclar tipos, pero en el registro cada lista guarda lo mismo: montos con montos, tuplas con tuplas.

### Práctica (en el navegador): Índices negativos y rebanadas en el editor

Vas a probar índices y rebanadas en el editor del laboratorio «Una lista como fila de cajas», en esta misma página. No instalas nada.

1. En el editor del laboratorio, borra todo y escribe `gastos = [45.10, 6.40, 14.20, 18.50, 3.20]`. Debajo, escribe `print(gastos[-2], gastos[:2], gastos[-2:])` y pulsa «Ejecutar».
2. Escribe `print(gastos[1:4], gastos[4:1], gastos[2:99])` y ejecuta.
3. Escribe `print(gastos[5])` y ejecuta. Después cámbialo por `print(gastos[5:])`.

**Qué observar:** en el paso 1 salen `18.5`, `[45.1, 6.4]` y `[18.5, 3.2]`: los dos primeros y los dos últimos. En el paso 2 salen `[6.4, 14.2, 18.5]`, `[]` (el inicio está después del fin) y `[14.2, 18.5, 3.2]` (el 99 se recorta al final, sin error). En el paso 3, `gastos[5]` da `IndexError: list index out of range`, pero `gastos[5:]` da `[]`: un índice suelto exige que la posición exista; una rebanada, no.

### En otros lenguajes

La misma lista en JavaScript, que no tiene índices negativos con corchetes pero sí un método para el último:

```
const gastos = [45.10, 6.40, 14.20, 18.50, 3.20];
console.log(gastos.at(-1));       // 3.2
console.log(gastos.slice(1, 4));  // [ 6.4, 14.2, 18.5 ]
console.log(gastos[5]);           // undefined
```

`slice(1, 4)` es la rebanada de Python con otro nombre, y con la misma regla: incluye el inicio y no el fin. La diferencia está en el índice fuera de rango: Python se detiene con `IndexError` y JavaScript devuelve `undefined` y sigue adelante, para que el problema aparezca más tarde, lejos de su causa.

## Recorrer con `for`, `enumerate` y `zip`

> **Imagínalo así.** Quien revisa un recibo de supermercado lo recorre renglón por renglón. A veces solo le importa el importe de cada renglón; a veces quiere el número de renglón («el 3 está mal cobrado»); a veces tiene dos hojas, la lista de productos y la lista de precios, y las lee a la vez, una al lado de la otra, como los dientes de una cremallera.

En Python se recorren **los elementos**, no los índices. Quien viene de otro lenguaje tiende a escribir `for i in range(len(gastos))` y después `gastos[i]`, que funciona pero es el camino largo. Lo directo es:

```
total = 0
for monto in gastos:
    total += monto
print("Total:", round(total, 2))
```

Cuando además necesitas el número de cada elemento, Python tiene **`enumerate`**, que entrega parejas de número y elemento. El argumento `start=1` hace que cuente desde 1, como cuenta una persona:

```
for n, monto in enumerate(gastos, start=1):
    print(f"Gasto {n}: {monto:.2f} USD")
```

```
Gasto 1: 45.10 USD
Gasto 2: 6.40 USD
Gasto 3: 14.20 USD
Gasto 4: 18.50 USD
Gasto 5: 3.20 USD
```

Y cuando tienes dos listas que van juntas, como las fechas y los montos del registro, **`zip`** las recorre a la vez y entrega, en cada vuelta, un elemento de cada una:

```
fechas = ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07"]
for fecha, monto in zip(fechas, gastos):
    print(fecha, f"{monto:6.2f}")
```

```
2026-12-01  45.10
2026-12-02   6.40
2026-12-04  14.20
2026-12-05  18.50
2026-12-07   3.20
```

Las dos parejas `n, monto` y `fecha, monto` son **desempaquetado** (*unpacking*): Python reparte los dos valores de cada pareja a dos nombres. Lo verás con más detalle al hablar de tuplas.

*Diagrama: **Tres maneras de recorrer una lista.** Arriba, `for monto in gastos`: un valor por vuelta. En el medio, `enumerate(gastos, start=1)`: cada vuelta entrega una pareja, el número (1, 2, 3, 4) y el monto. Abajo, `zip(fechas, gastos)`: dos filas de cajas, una de fechas y otra de montos, y cada vuelta toma una de cada fila, de la misma columna. Si una lista es más corta, el recorrido termina con ella.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/03-listas-y-tuplas.html#03-diagrama-2))

Hay un detalle de `zip` que conviene saber: si las listas tienen largos distintos, se detiene en la más corta, sin avisar. Eso esconde errores (una fecha sin monto desaparece en silencio). Desde Python 3.10 puedes pedir que avise con `zip(fechas, gastos, strict=True)`: si los largos no coinciden, da `ValueError: zip() argument 2 is shorter than argument 1`. Para el registro, que debe tener una fecha por monto, `strict=True` es un buen hábito. Para recorrer al revés, `reversed(gastos)` entrega los elementos del último al primero sin modificar la lista.

El programa `02_recorrer.py` tiene los tres recorridos.

## Ordenar con `sorted` y `sort`, con `key` y `lambda`; `len`, `sum`, `min`, `max`

> **Imagínalo así.** Una bibliotecaria con fichas de libros puede ordenarlas por título, por autor o por año: las mismas fichas, distinto criterio. No cambia las fichas; cambia el campo por el que mira. Y puede ordenar el fichero original o armar una copia ordenada y dejar el original como estaba.

Python ofrece las dos cosas, con dos nombres parecidos que conviene no confundir. **`sorted(gastos)`** es una función que devuelve una **lista nueva**, ordenada, y deja la original intacta. **`gastos.sort()`** es un método que ordena **la misma lista** por dentro y devuelve `None`, es decir, nada:

```
print(sorted(gastos))
print(sorted(gastos, reverse=True))
print(gastos)
resultado = gastos.sort()
print(resultado, gastos)
```

```
[3.2, 6.4, 14.2, 18.5, 45.1]
[45.1, 18.5, 14.2, 6.4, 3.2]
[45.1, 6.4, 14.2, 18.5, 3.2]
None [3.2, 6.4, 14.2, 18.5, 45.1]
```

El error clásico es escribir `gastos = gastos.sort()`: la lista ordenada queda bien, pero el nombre `gastos` pasa a apuntar a `None`, y en la línea siguiente el programa se cae. Si necesitas el resultado, usa `sorted`; si solo quieres reordenar la lista que ya tienes, `sort`. `sorted` además acepta cualquier cosa que se pueda recorrer: una lista, una tupla, un texto o un diccionario.

Ordenar números es fácil, pero casi nunca ordenas números sueltos: ordenas gastos por monto, o descripciones por largo. Para eso está el parámetro **`key`**, una función que Python aplica a cada elemento para obtener el valor por el cual comparar. Una **función anónima** (*lambda*) es una función escrita en una línea, sin nombre, ideal para un `key` corto; las funciones en general, con `def`, están en [Fundamentos de programación](https://aaramirez.github.io/fundamentos-programacion/07-funciones.html):

```
palabras = ["Mercado", "Taxi", "Agua", "Libro", "Café"]
print(sorted(palabras, key=len))
print(sorted(palabras, key=lambda p: p.lower()))
```

```
['Taxi', 'Agua', 'Café', 'Libro', 'Mercado']
['Agua', 'Café', 'Libro', 'Mercado', 'Taxi']
```

`key=len` ordena por largo; `lambda p: p.lower()` ordena ignorando mayúsculas (sin él, una palabra en minúscula iría después de todas las que empiezan con mayúscula). Fíjate en que `Taxi`, `Agua` y `Café` tienen el mismo largo, 4, y salen en el mismo orden en que venían: el ordenamiento de Python es **estable** (*stable*), lo que significa que los empates conservan su orden original. Eso permite ordenar en dos pasos: primero por un criterio secundario y luego por el principal.

*Diagrama: **Ordenar: una lista nueva o la misma, y la clave que decide.** A la izquierda, `sorted(gastos)`: la lista original no cambia y la función devuelve una lista nueva ordenada. A la derecha, `gastos.sort()`: la misma lista queda ordenada y la llamada devuelve `None`. Abajo, `sorted(GASTOS, key=lambda g: g[3])`: de cada gasto se toma el cuarto valor, el monto, se ordena por esos números y se devuelven los gastos completos: Taxi 6.40, Agua 14.20, Mercado 45.10.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/03-listas-y-tuplas.html#03-diagrama-3))

Para resumir una lista, Python tiene cuatro funciones listas para usar: `len` (cuántos hay), `sum` (la suma), `min` y `max`. Con los montos de diciembre dan `5`, `87.4`, `3.2` y `45.1`, y el promedio es `sum(gastos) / len(gastos)`, que da `17.48`. `min` y `max` también aceptan `key`: `max(GASTOS, key=lambda g: g[3])` devuelve el gasto completo de mayor monto, no solo el monto. Con una lista vacía hay que tener cuidado: `sum([])` da `0`, pero `max([])` da `ValueError: max() iterable argument is empty` y el promedio da `ZeroDivisionError`. El capítulo 10 enseña cómo manejar esos casos; por ahora, ten presente que una lista vacía es una posibilidad real.

### Práctica (en la terminal): Ordena los gastos y cambia la clave

Vas a correr el programa del capítulo en tu computador. Necesitas Python 3.11 o más nuevo y la carpeta `gastos` ([gastos.zip](https://aaramirez.github.io/programacion-python/gastos.zip)), abierta en una terminal en su carpeta raíz. Si todavía no tienes Python instalado, el [capítulo 8](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html) lo explica; hasta entonces puedes usar el editor de la página.

```
# Windows
py cap03_listas_y_tuplas/03_ordenar.py
py cap03_listas_y_tuplas/05_tuplas.py

# macOS y Linux
python3 cap03_listas_y_tuplas/03_ordenar.py
python3 cap03_listas_y_tuplas/05_tuplas.py
```

1. Corre el primer programa y compara la línea de `sorted` con la de `gastos` que le sigue.
2. Abre `05_tuplas.py` en un editor de texto. Cambia `reverse=True` por `reverse=False` en la línea de `por_monto` y vuelve a correrlo.
3. En el mismo archivo, cambia `key=lambda g: g[3]` por `key=lambda g: g[1]` y vuelve a correrlo.

**Qué observar:** en el paso 1, `sorted` devuelve una lista ordenada y la original queda igual; después de `sort()`, la original cambia y `resultado` vale `None`. En el paso 2, las tres líneas del final pasan de los mayores montos (45.1, 42.3, 38.65) a los menores (3.2, 6.4, 8.9). En el paso 3, ordena por descripción: `Agua`, `Café` y `Cine` primero. La lista de tuplas se ordena entera; solo cambia por cuál de los cuatro valores se compara.

## Comprensiones de listas: transformar y filtrar en una línea

> **Imagínalo así.** Un pedido de oficina dice: «de la pila de facturas, sácame los importes de las que pasan de 10 USD». No dice «abre un cajón vacío, toma la primera factura, mira, si pasa de 10 la copias…». Dice **qué quieres** y de dónde, no **cómo** hacerlo paso a paso. La comprensión es ese pedido escrito en Python.

Una **comprensión de listas** (*list comprehension*) arma una lista nueva a partir de otra, en una sola línea que dice qué va en la lista, de dónde sale y, si hace falta, qué condición tiene que cumplir. Es una de las características que más identifican a Python. Mira el mismo filtro de dos formas, los gastos de más de 10 USD:

```
grandes = []
for monto in gastos:
    if monto > 10:
        grandes.append(monto)

grandes = [monto for monto in gastos if monto > 10]
```

Las dos dan `[45.1, 14.2, 18.5]`. La forma de la comprensión es siempre `[qué for nombre in de_dónde if condición]`, y el `if` es opcional. La parte de «qué» puede ser el elemento mismo o una transformación:

```
con_recargo = [round(monto * 1.10, 2) for monto in gastos]
print(con_recargo)
```

```
[49.61, 7.04, 15.62, 20.35, 3.52]
```

Con los dos usos juntos, transformar y filtrar, `[round(m * 1.10, 2) for m in gastos if m < 10]` da `[7.04, 3.52]`: el recargo del 10 % de los gastos chicos. Y con el `if` **antes** del `for` y con un `else` se elige entre dos valores para cada elemento, en lugar de filtrar: `["grande" if m > 10 else "chico" for m in gastos]` da `['grande', 'chico', 'grande', 'grande', 'chico']`. La regla para no confundirlas: el `if` al final **quita** elementos; el `if ... else` al principio **cambia** elementos pero deja los mismos.

*Diagrama: **Del bucle a la comprensión.** A la izquierda, el bucle de cuatro líneas: la lista `grandes` vacía, el `for`, el `if` y el `append`. A la derecha, la comprensión de una línea con tres franjas de color: lo que va en la lista (`monto`), el recorrido (`for monto in gastos`) y el filtro (`if monto > 10`). Las dos dan `[45.10, 14.20, 18.50]`.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/03-listas-y-tuplas.html#03-diagrama-4))

Un caso muy común en el registro es convertir las partes de una línea de texto en números: `[float(p) for p in "45.10,6.40,14.20".split(",")]` da `[45.1, 6.4, 14.2]`. Esa línea reemplaza un bucle completo. Hay un límite de buen gusto: una comprensión es para una idea. Si necesita dos `for` anidados, tres condiciones o no cabe en una línea de unos 80 caracteres, un bucle normal se lee mejor. Que sea corta no la hace mejor; que sea clara, sí. Los ejemplos están en `cap03_listas_y_tuplas/04_comprensiones.py`. Las comprensiones entre paréntesis, que no arman la lista completa, son **expresiones generadoras** (*generator expressions*) y son el tema del [capítulo 5](https://aaramirez.github.io/programacion-python/05-iteradores-y-generadores.html).

> **Laboratorio interactivo: De bucle a comprensión: el mismo filtro de gastos escrito de las dos formas**
>
> Elige una categoría, mueve el deslizador del monto mínimo y escoge qué guardar de cada gasto: el monto, la descripción o el monto con recargo. El laboratorio marca en la tabla los gastos que pasan el filtro, escribe el bucle y la comprensión lado a lado y muestra la lista que resulta. «Correr los dos en Python de verdad» ejecuta ambos programas con Pyodide y confirma que dan lo mismo.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/03-listas-y-tuplas.html#03-lab-2

## Tuplas: valores que van juntos y no cambian; desempaquetar

> **Imagínalo así.** Un recibo ya impreso: fecha, comercio, categoría e importe van juntos en una sola hoja. Nadie le cambia el importe con lapicero; si hay un error, se emite otro recibo. Una lista es más bien la libreta donde se anota y se corrige. La tupla es el recibo.

Una **tupla** (*tuple*) es una secuencia de valores como la lista, pero **inmutable** (*immutable*): una vez creada no se puede cambiar, ni agregar ni quitar elementos. Se escribe entre paréntesis. En el registro, el gasto completo es una tupla de cuatro valores, con la fecha como texto:

```
primero = ("2026-11-03", "Mercado", "comida", 42.30)
print(primero[1], primero[3])
```

```
Mercado 42.3
```

Se lee por índice igual que una lista, pero escribir en una posición falla: `primero[3] = 40.00` da `TypeError: 'tuple' object does not support item assignment`. ¿Para qué querría alguien una lista que no se puede cambiar? Por tres razones. Una, **señalar la intención**: quien lee el programa sabe que esos cuatro valores forman un registro y no van a cambiar. Dos, **seguridad**: nadie, por error, modifica un gasto desde otra parte del programa. Y tres, que una tupla de textos y números se puede usar como **clave de un diccionario**, algo que una lista no permite; el [capítulo 4](https://aaramirez.github.io/programacion-python/04-diccionarios-y-conjuntos.html) lo muestra con un ejemplo.

Lo más útil de una tupla es el **desempaquetado** (*unpacking*): repartir sus valores a varios nombres en una sola línea.

```
fecha, descripcion, categoria, monto = primero
print(f"{descripcion} ({categoria}) {monto:.2f} USD el {fecha}")
```

```
Mercado (comida) 42.30 USD el 2026-11-03
```

Eso es mucho más legible que `primero[1]` y `primero[3]`. El desempaquetado funciona también directamente en el `for`, que es como se recorren los doce gastos:

```
for fecha, descripcion, categoria, monto in GASTOS:
    print(fecha, descripcion, monto)
```

Con una estrella, un nombre recoge «el resto»: `primera, *medio, ultima = montos` deja el primer monto en `primera`, el último en `ultima` y todos los demás en una lista llamada `medio`. Y el truco favorito para intercambiar dos valores sin una variable auxiliar, `a, b = b, a`, es un desempaquetado de una tupla armada al vuelo. Un detalle de escritura: una tupla de **un solo** elemento necesita coma, `(5,)`, porque `(5)` son solo paréntesis alrededor de un número y su tipo es `int`.

*Diagrama: **Una tupla y su desempaquetado.** Arriba, la tupla `primero` con cuatro cajas, de 0 a 3: `"2026-11-03"`, `"Mercado"`, `"comida"` y `42.30`. Debajo, la línea `fecha, descripcion, categoria, monto = primero` con una flecha de cada caja al nombre que le toca. Abajo, la lista `GASTOS` como una fila de doce tuplas, una por gasto.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/03-listas-y-tuplas.html#03-diagrama-5))

Una lista de tuplas es un registro sencillo: cada tupla es un gasto, y la lista guarda los doce. Para ordenarla por monto, el `key` toma el cuarto valor de cada tupla:

```
por_monto = sorted(GASTOS, key=lambda g: g[3], reverse=True)
for g in por_monto[:3]:
    print(g[3], g[1])
```

```
45.1 Mercado
42.3 Mercado
38.65 Mercado
```

El programa `05_tuplas.py` tiene los doce gastos completos y todo lo de esta sección. Verás que `sum(g[3] for g in GASTOS)` redondeado da `275.99`, el total del registro. También verás el punto débil de las tuplas: `g[3]` no dice que es el monto. Hay que acordarse de qué posición es cada cosa, y con más campos eso se vuelve difícil de leer. Python tiene dos remedios, que llegarán en su momento: los diccionarios, en el siguiente capítulo, donde cada dato lleva su nombre, y las clases de datos, en el [capítulo 6](https://aaramirez.github.io/programacion-python/06-clases-y-objetos.html).

> **En la práctica.** **Las filas de una base de datos son tuplas.** Cuando un programa de Python le pide filas a una base de datos con el módulo `sqlite3` (una base de datos pequeña, *database*, que guarda sus tablas en un solo archivo) de la biblioteca estándar, `cursor.fetchall()` devuelve **una lista de tuplas**: una tupla por fila, con un valor por columna, en el orden de la **consulta** (*query*, la pregunta que le haces a la base). Por ejemplo, una fila de gastos llega como `('2026-12-07', 'Café', 'comida', 3.2)`. Por eso desempaquetar en el `for` es el idioma de Python para recorrer resultados de una consulta, y por eso conviene tener claro qué es una lista de tuplas: es la forma en que se mueven los datos tabulares entre las bases de datos y el resto del programa. La documentación de [sqlite3](https://docs.python.org/es/3/library/sqlite3.html) lo muestra con ejemplos.

## Dos nombres para la misma lista: copiar frente a compartir

> **Imagínalo así.** Dos personas tienen cada una una llave de la misma casa. Si una entra y mueve un mueble, la otra lo ve movido: la casa es una sola. Una fotocopia del plano de la casa, en cambio, es otra hoja: si alguien la raya, la casa no cambia. Asignar una lista a otro nombre es dar una llave más. Copiarla es sacar la fotocopia.

En el capítulo 2 viste que una variable es una **etiqueta** pegada a un objeto, no una caja que lo contiene. Con las listas, eso tiene una consecuencia que sorprende:

```
gastos = [45.10, 6.40, 14.20]
b = gastos
b.append(99.99)
print(gastos)
print(b is gastos)
```

```
[45.1, 6.4, 14.2, 99.99]
True
```

La línea `b = gastos` **no copia nada**: pega una segunda etiqueta, `b`, a la misma lista. Al agregarle un elemento por `b`, también aparece cuando miras `gastos`, porque solo hay una lista. El operador `is` pregunta justo eso: si dos nombres señalan **el mismo objeto**. Es distinto de `==`, que pregunta si dos objetos **tienen los mismos valores**. Dos listas copiadas son `==` pero no `is`.

Para tener una lista independiente hay que copiarla, y Python ofrece tres formas equivalentes: `gastos.copy()`, `gastos[:]` y `list(gastos)`. Después de cualquiera, cada lista vive sola: agregarle a una no cambia a la otra.

```
c = gastos.copy()
c.append(1.00)
print(gastos, c)
```

Pero esas tres copias son **superficiales** (*shallow copy*): copian la fila de cajas, no lo que hay dentro de ellas. Si la lista contiene otras listas, la copia y el original **comparten las de adentro**:

```
filas = [["Mercado", 45.10], ["Taxi", 6.40]]
copia = filas.copy()
copia[0][1] = 0
print(filas)
```

```
[['Mercado', 0], ['Taxi', 6.4]]
```

Cambiaste la copia y se cambió el original. Para copiar también lo de adentro está `copy.deepcopy(filas)`, del módulo `copy` de la biblioteca estándar, que hace una **copia profunda** (*deep copy*). Una tupla de textos y números no tiene nada que cambiar por dentro, y por eso una lista de tuplas es una elección segura para los datos del registro: lo único que puede cambiar es la lista.

*Diagrama: **Compartir o copiar.** A la izquierda, `b = gastos`: las etiquetas `gastos` y `b` apuntan a la misma lista, así que `b.append(99.99)` se ve desde las dos y `b is gastos` da `True`. En el medio, `c = gastos.copy()`: dos listas separadas con los mismos valores; agregar a `c` no cambia a `gastos`. A la derecha, la copia superficial de una lista de listas: `filas` y `copia` son dos listas, pero las listas de adentro son las mismas, y `copy.deepcopy` copia también esas.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/03-listas-y-tuplas.html#03-diagrama-6))

El mismo efecto aparece, sin que se note, con las funciones. Una función que recibe una lista recibe **la lista misma**, no una copia: si la modifica por dentro, el cambio se ve afuera.

```
def agregar(monto, lista):
    lista.append(monto)

mios = [1.0]
agregar(2.0, mios)
print(mios)
```

Imprime `[1.0, 2.0]`. A veces es lo que quieres; otras, una sorpresa. Es la misma raíz de la trampa del valor por defecto mutable que viste en el [capítulo 1](https://aaramirez.github.io/programacion-python/01-por-que-python.html): una lista que vive más tiempo de lo que creías, compartida por quien no lo esperaba. El programa `06_copiar_o_compartir.py` junta estos casos.

> **Laboratorio interactivo: Dos variables, una lista: cambia una y mira qué le pasa a la otra**
>
> Elige cómo se crea `b`: con `b = a`, con `a.copy()`, con `a.copy()` sobre una lista de listas o con `copy.deepcopy`. Después agrega un elemento por `a`, por `b` o cambia un monto desde `b`. El laboratorio dibuja las listas como tarjetas numeradas, con las etiquetas que apuntan a cada una, y escribe lo que mostraría Python, incluidos `a is b` y `a == b`. Mira cuántas tarjetas hay en cada caso.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/03-listas-y-tuplas.html#03-lab-3

### Práctica (en el navegador): Dibuja las etiquetas con Python Tutor

Vas a ver cómo Python tiene las listas en memoria con una herramienta pública, gratuita y sin registro. Abre [Python Tutor](https://pythontutor.com/) y elige «Start visualizing your code now» (Python 3).

1. Pega estas tres líneas y pulsa «Visualize Execution»: `gastos = [45.10, 6.40, 14.20]`, `b = gastos`, `b.append(99.99)`. Avanza paso a paso con «Next».
2. Cambia la segunda línea por `b = gastos.copy()` y vuelve a visualizar.
3. Prueba con `filas = [["Mercado", 45.10], ["Taxi", 6.40]]`, `copia = filas.copy()` y `copia[0][1] = 0`.

**Qué observar:** en el paso 1, las dos etiquetas, `gastos` y `b`, tienen flechas a **la misma** lista, y por eso la lista con `99.99` es una sola. En el paso 2 aparecen dos listas separadas y la segunda flecha apunta a la copia. En el paso 3 hay dos listas grandes, pero las dos tienen flechas a las **mismas** listas de adentro: eso es una copia superficial.

## Lo que te llevas

**Una colección y una operación que se aplica a cada elemento.** La lista guarda muchos valores en orden; se lee por índice desde 0 o desde el final con `-1`, se corta con rebanadas y se modifica con `append`, `insert`, `remove`, `pop` y `del`. Se recorre con `for monto in gastos`, con `enumerate` cuando hace falta el número y con `zip` para dos listas a la vez. Se ordena con `sorted`, que arma una lista nueva, o con `sort`, que cambia la misma y devuelve `None`, y `key` decide por qué se ordena. Una comprensión de listas, `[qué for x in de_dónde if condición]`, transforma y filtra en una línea. Una tupla agrupa valores que van juntos y no cambian, y se desempaqueta en nombres. Y asignar una lista a otro nombre no la copia: `b = a` son dos etiquetas de la misma lista, y copiar es `a.copy()`.

## Pruébate

### Pruébate

- **Con `gastos = [45.10, 6.40, 14.20, 18.50, 3.20]`, ¿qué dan `gastos[-2]` y `gastos[1:-1]`?**
  Respuesta: `gastos[-2]` es `18.5`, el penúltimo. `gastos[1:-1]` va del corte 1 al corte que está antes del último: `[6.4, 14.2, 18.5]`.
- **¿Qué diferencia hay entre `sorted(gastos)` y `gastos.sort()`?**
  Respuesta: `sorted` devuelve una lista nueva ordenada y deja la original igual. `sort` ordena la misma lista y devuelve `None`. Por eso `gastos = gastos.sort()` deja `None` en `gastos`.
- **¿Para qué sirve `start=1` en `enumerate(gastos, start=1)`?**
  Respuesta: Para que el contador empiece en 1 en lugar de 0, y los números se lean como los cuenta una persona: gasto 1, gasto 2, gasto 3.
- **Escribe como comprensión: los montos de `gastos` menores de 10 USD, con el doble de su valor.**
  Respuesta: `[m * 2 for m in gastos if m < 10]`. Para los montos de ejemplo da `[12.8, 6.4]`.
- **¿Por qué `(5)` no es una tupla y `(5,)` sí?**
  Respuesta: Porque en `(5)` los paréntesis solo agrupan, y el valor es el entero 5. La coma es la que hace la tupla: `(5,)` es una tupla de un elemento.
- **Después de `b = gastos` y `b.append(99.99)`, ¿cuántos elementos tiene `gastos`? ¿Y si la segunda línea fuera `b = gastos.copy()`?**
  Respuesta: En el primer caso, `gastos` tiene un elemento más, porque `b` y `gastos` son la misma lista. Con `copy()`, `gastos` no cambia: `b` es otra lista.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es Timsort y por qué Python lo usa para `sorted` y `sort`?
   Pista: busca «Timsort» y «Tim Peters» en la documentación de Python.
2. ¿Qué estructura de la biblioteca estándar conviene si siempre insertas al principio, o por los dos extremos?
   Pista: busca «collections.deque» en la documentación del módulo `collections` y compara con `list`.
3. ¿Qué significa que un objeto sea *hashable*, y por qué una tupla de textos y números puede serlo, pero una lista no?
   Pista: busca «hashable» en el glosario de la documentación de Python.
4. ¿Qué es `collections.namedtuple` y qué problema de las tuplas resuelve?
   Pista: busca «namedtuple» en la documentación del módulo `collections`.

## Para saber más

### Para saber más

- [Estructuras de datos](https://docs.python.org/es/3/tutorial/datastructures.html) · el capítulo del tutorial oficial sobre listas, tuplas, conjuntos y diccionarios, en español
- [Ordenar con Python](https://docs.python.org/es/3/howto/sorting.html) · la guía oficial de sorted, sort, key y la estabilidad del orden, en español
- [Tipos de secuencia](https://docs.python.org/es/3/library/stdtypes.html) · la referencia de listas, tuplas y rebanadas en la biblioteca estándar, en español
- [El módulo copy](https://docs.python.org/es/3/library/copy.html) · copia superficial y profunda, en español
- [PEP 3132](https://peps.python.org/pep-3132/) · la propuesta de mejora de Python (Python Enhancement Proposal) que agregó primera, *medio, ultima = …, en inglés
- [Python Tutor](https://pythontutor.com/) · el visualizador gratuito y sin registro que dibuja cada lista como cajas con flechas, en inglés
