---
titulo: "Diccionarios y conjuntos"
curso: "Programación en Python"
posicion: "Capítulo 04 de 11"
url: https://aaramirez.github.io/programacion-python/04-diccionarios-y-conjuntos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Diccionarios y conjuntos

*Con los gastos en una lista de tuplas, el registro ya guarda todo, pero preguntarle algo es incómodo: ¿cuánto se gastó en comida?, ¿cuántos gastos hubo en casa?, ¿qué descripciones se repiten? Para eso Python tiene dos colecciones que no funcionan por posición. El diccionario guarda valores bajo un nombre y los encuentra por ese nombre; el conjunto guarda valores sin repetir y responde si algo está o no. En este capítulo cada gasto pasa a ser un diccionario con sus datos con nombre, calculas el total y la cuenta por categoría con defaultdict y Counter, quitas repetidos y comparas meses con operaciones de conjuntos, y mides por qué buscar por clave es tan rápido.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-python/04-diccionarios-y-conjuntos.html.

Este capítulo resuelve el segundo problema del registro: **responder preguntas sobre los gastos**. En el [capítulo 3](https://aaramirez.github.io/programacion-python/03-listas-y-tuplas.html) los doce gastos quedaron en una lista de tuplas, y `g[3]` era el monto. Aquí cada gasto pasa a ser un **diccionario**, donde el monto se llama `"monto"`, y el registro aprende a calcular el total por categoría. Las colecciones en general están en [Fundamentos de programación](https://aaramirez.github.io/fundamentos-programacion/09-colecciones.html); cómo funcionan por dentro las tablas hash está en [Algoritmos y estructuras de datos](https://aaramirez.github.io/algoritmos/05-tablas-hash.html).

## Diccionarios: claves y valores

> **Imagínalo así.** Una agenda de contactos no se lee de la página 1 a la última para encontrar a alguien: se abre por el nombre. Cada entrada tiene un nombre (la clave) y unos datos (el valor). Y en la agenda no hay dos entradas con el mismo nombre; si agregas uno repetido, lo que haces es corregir el que ya estaba.

Un **diccionario** (*dictionary*, `dict`) es una colección de **pares** de **clave** (*key*) y **valor** (*value*), escrita entre llaves, con dos puntos entre cada clave y su valor. Se lee por clave en lugar de por posición. Un gasto del registro queda así:

```
gasto = {"fecha": "2026-12-07", "descripcion": "Café",
         "categoria": "comida", "monto": 3.20}
print(gasto["descripcion"])
print(len(gasto))
print("monto" in gasto, "propina" in gasto)
```

```
Café
4
True False
```

Fíjate en el cambio con respecto a la tupla del capítulo anterior: `gasto["monto"]` dice qué es lo que lees, y `g[3]` no. Las claves casi siempre son textos, pero pueden ser números, tuplas o cualquier valor del que Python pueda calcular un **hash** (*hashable*: un número de búsqueda que identifica al valor), por ejemplo textos, números y tuplas de ellos. Una lista no puede ser clave: `{[1]: 2}` da `TypeError: unhashable type: 'list'`. Las claves no se repiten, y desde Python 3.7 el diccionario **recuerda el orden** en que se agregaron.

Una tupla sirve de clave cuando un dato se identifica con dos valores a la vez. Aquí, el monto de cada categoría en cada fecha:

```
por_dia = {}
for fecha, categoria, monto in [("2026-12-01", "comida", 45.10),
                                ("2026-12-02", "transporte", 6.40),
                                ("2026-12-07", "comida", 3.20)]:
    por_dia[(fecha, categoria)] = monto
print(por_dia[("2026-12-02", "transporte")])
print(("2026-12-07", "comida") in por_dia, ("2026-12-07", "casa") in por_dia)
```

```
6.4
True False
```

La clave es la pareja completa `(fecha, categoria)`. Una tupla que contiene una lista sí es inmutable, pero no es *hashable* y no serviría de clave.

¿Cómo hace Python para encontrar una clave sin recorrer todos los pares? Calcula, a partir de la clave, un número entero con la función `hash` y usa ese número para ir directo a una ranura de una tabla interna. Es una **tabla hash** (*hash table*), y por eso buscar es rápido aunque el diccionario sea enorme. La figura lo resume.

*Diagrama: **Un diccionario y su tabla hash, resumida.** A la izquierda, el diccionario `topes` con cinco pares: `"comida"` 150.00, `"transporte"` 40.00, `"casa"` 90.00, `"ocio"` 35.00 y `"salud"` 20.00. A la derecha, `topes["ocio"]` por dentro: la clave pasa por `hash`, que da un número entero; con él se elige una ranura de una tabla de ocho, y en esa ranura está `"ocio"` con su valor. No se recorren los demás pares. Las posiciones son de ejemplo: para los textos, el hash cambia de una ejecución a otra.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/04-diccionarios-y-conjuntos.html#04-diagrama-1))

## Leer, agregar y actualizar; `get` para claves que pueden no estar

Con corchetes se lee, se agrega y se actualiza; la diferencia depende de si la clave ya existe:

```
gasto["monto"] = 3.50             # la clave existe: se actualiza
gasto["nota"] = "con medialuna"   # la clave es nueva: se agrega
nota = gasto.pop("nota")          # quita la clave y devuelve su valor
del gasto["monto"]                # quita la clave
topes = {"comida": 150.00, "transporte": 40.00, "casa": 90.00}
topes.update({"ocio": 35.00, "salud": 20.00})   # agrega varios pares
```

Lo que no hacen los corchetes es tolerar una clave que falta. `topes["regalos"]` da `KeyError: 'regalos'`, un error de clave (*KeyError*), y el programa se detiene. Eso es bueno cuando la clave **debe** estar y su ausencia es un error. Pero a veces la ausencia es normal, y para eso existe el método **`get`**:

```
print(topes.get("ocio"))
print(topes.get("regalos"))
print(topes.get("regalos", "sin tope"))
```

```
35.0
None
sin tope
```

`get` devuelve `None` si la clave no está, o el valor por defecto que le pases como segundo argumento. La regla práctica: corchetes cuando la clave tiene que estar, `get` cuando puede faltar y sabes qué hacer en ese caso. `None` es el valor de «nada» de Python, y su comparación con `null` y `undefined` de JavaScript está en el [curso de JavaScript](https://aaramirez.github.io/javascript/02-valores-tipos-y-coercion.html). Desde Python 3.9 también se pueden combinar dos diccionarios con `|`: `{"a": 1} | {"b": 2}` da `{'a': 1, 'b': 2}`.

*Diagrama: **Leer una clave: corchetes o `get`.** Arriba, el diccionario `topes`. A la izquierda, con corchetes: `topes["comida"]` da 150.00 y `topes["regalos"]` se detiene con `KeyError`. A la derecha, con `get`: `topes.get("comida")` da 150.00, `topes.get("regalos")` da `None` y `topes.get("regalos", "sin tope")` da `"sin tope"`. Abajo, la regla: corchetes cuando la clave debe estar; `get` cuando puede faltar.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/04-diccionarios-y-conjuntos.html#04-diagrama-2))

## Recorrer claves, valores y pares con `items`

> **Imagínalo así.** De una agenda de contactos puedes querer solo los nombres, solo los teléfonos o las dos cosas juntas, nombre con su teléfono. Son tres maneras de recorrer la misma agenda.

Un diccionario ofrece tres «vistas». Recorrerlo directamente da sus claves; `.values()` da los valores y `.items()` da los **pares** como tuplas de dos, que se desempaquetan en el `for`, como en el capítulo anterior:

```
totales = {"comida": 129.25, "casa": 75.94, "transporte": 31.40,
           "ocio": 30.50, "salud": 8.90}
for categoria, monto in totales.items():
    print(f"{categoria:<12}{monto:>8.2f}")
print(round(sum(totales.values()), 2))
```

```
comida        129.25
casa           75.94
transporte     31.40
ocio           30.50
salud           8.90
275.99
```

`list(totales.keys())` da la lista de claves, y `sum(totales.values())` suma los valores: `275.99`, el total del registro. Para ordenar un diccionario por valor, se ordenan sus pares con una clave: `sorted(totales.items(), key=lambda par: par[1], reverse=True)` deja la categoría que más pesa primero. Y así como existen las comprensiones de listas, existen las **comprensiones de diccionarios** (*dict comprehensions*): `{c: round(m / total * 100, 1) for c, m in totales.items()}` arma un diccionario nuevo con el porcentaje de cada categoría: `{'comida': 46.8, 'casa': 27.5, 'transporte': 11.4, 'ocio': 11.1, 'salud': 3.2}`. El programa `02_recorrer.py` lo tiene completo.

## Contar y agrupar: el total de gastos por categoría, con `defaultdict` y `Counter`

> **Imagínalo así.** Al cierre del mes, quien lleva las cuentas sentadas con un montón de recibos hace cajas: una por categoría. Toma un recibo, mira su categoría y lo suma a la caja que corresponde; si es la primera vez que ve esa categoría, saca una caja nueva y vacía. Eso es agrupar.

Calcular el total por categoría es el uso más común de un diccionario en el registro. El primer intento, con un diccionario común, choca con el problema de la clave que todavía no existe:

```
totales = {}
for g in GASTOS:
    totales[g["categoria"]] += g["monto"]
```

La primera vez que aparece `"comida"`, `+=` intenta **leer** `totales["comida"]` para sumarle, y falla con `KeyError: 'comida'`. Hay tres formas de resolverlo, de la más larga a la más corta:

```
# 1. preguntar antes
if g["categoria"] not in totales:
    totales[g["categoria"]] = 0
totales[g["categoria"]] += g["monto"]

# 2. get con un valor por defecto
totales[g["categoria"]] = totales.get(g["categoria"], 0) + g["monto"]

# 3. defaultdict
from collections import defaultdict
totales = defaultdict(float)
for g in GASTOS:
    totales[g["categoria"]] += g["monto"]
```

Un **`defaultdict`** (*diccionario con valor por defecto*), del módulo `collections` de la biblioteca estándar, es un diccionario que, ante una clave que no existe, la crea con el valor que da la función que le pasaste: `float()` da `0.0`, `int()` da `0`, `list()` da una lista vacía. Es la solución más usada, y es la que tiene `por_categoria` en el paquete final del registro. Con los doce gastos, el resultado es el de la figura. Aquí se suma con `float` y se redondea al mostrar: la suma de comida es en realidad `129.24999999999997`, y se muestra como 129.25. El registro final usa `Decimal`, que da el valor exacto, desde el [capítulo 6](https://aaramirez.github.io/programacion-python/06-clases-y-objetos.html).

*Diagrama: **Agrupar por categoría.** A la izquierda, cinco gastos de ejemplo. Cada uno va a la caja de su categoría. A la derecha, el resultado con los doce gastos: comida 129.25 (redondeado al mostrar) con 4 gastos, casa 75.94 con 3, transporte 31.40 con 2, ocio 30.50 con 2 y salud 8.90 con 1. Abajo, la línea que lo hace, `totales[g["categoria"]] += g["monto"]`, sobre un `defaultdict(float)`.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/04-diccionarios-y-conjuntos.html#04-diagrama-3))

Contar cuántos gastos hay en cada categoría es todavía más común, y tiene su propia herramienta: **`Counter`** (*contador*), un diccionario especializado en contar.

```
from collections import Counter
cuenta = Counter(g["categoria"] for g in GASTOS)
print(cuenta)
print(cuenta.most_common(2))
print(cuenta["salud"], cuenta["regalos"])
```

```
Counter({'comida': 4, 'casa': 3, 'transporte': 2, 'ocio': 2, 'salud': 1})
[('comida', 4), ('casa', 3)]
1 0
```

`Counter` recibe cualquier cosa que se pueda recorrer y cuenta cuántas veces aparece cada valor. `most_common(2)` da los dos más frecuentes, y una clave que no existe da `0` en lugar de `KeyError`. La expresión entre paréntesis, sin corchetes, es una expresión generadora, que verás en el [capítulo 5](https://aaramirez.github.io/programacion-python/05-iteradores-y-generadores.html). Cuando lo que se acumula no es un número sino una lista de cosas, `defaultdict(list)` agrupa: `grupos[g["categoria"]].append(g["descripcion"])` deja `grupos["casa"]` con `['Luz', 'Internet', 'Agua']`. El programa `03_contar_y_agrupar.py` hace las tres formas, la cuenta y el agrupado.

> **Laboratorio interactivo: Agrupador: escribe gastos con su categoría y mira cómo se arma el diccionario de totales**
>
> Elige cómo se acumula (diccionario común, con `if`, con `get` o con `defaultdict`), escribe un gasto y agrégalo: cada categoría es una clave con su barra de total y su cuenta. Con el diccionario común, la primera vez que aparece una categoría el laboratorio muestra el `KeyError`. «Cargar los 12 gastos» deja los totales del registro. Más abajo, un editor con el programa en Python de verdad.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/04-diccionarios-y-conjuntos.html#04-lab-1

### Práctica (en el navegador): Rompe el diccionario a propósito

Vas a provocar el `KeyError` y arreglarlo, en el editor del laboratorio «Agrupador», en esta misma página.

1. En el editor del laboratorio, pulsa «Ejecutar» sin cambiar nada y mira los totales y el `Counter`.
2. Cambia `totales = defaultdict(float)` por `totales = {}` y ejecuta.
3. Cambia la línea `totales[categoria] += monto` por `totales[categoria] = totales.get(categoria, 0) + monto` y ejecuta.

**Qué observar:** en el paso 1 salen las cinco categorías, de mayor a menor (comida 129.25, casa 75.94, transporte 31.40, ocio 30.50 y salud 8.90) y el `Counter` con 4, 3, 2, 2 y 1. En el paso 2 el programa se detiene con `KeyError: 'comida'`, en la línea del `+=`: el diccionario común no inventa la clave. En el paso 3 vuelve a funcionar con el mismo resultado, sin `defaultdict`: `get` devolvió 0 la primera vez que vio cada categoría.

## Conjuntos: valores sin repetir, unión e intersección

> **Imagínalo así.** La lista de invitados de una fiesta no cuenta dos veces a quien fue invitado por dos amigos: alguien está en la lista o no está. Y con dos listas de invitados se pueden hacer preguntas de grupo: ¿quiénes vienen a las dos fiestas?, ¿quiénes vienen a alguna de ellas?, ¿quiénes solo a la primera?

Un **conjunto** (*set*) es una colección de valores **sin repetir** y **sin orden**: solo importa si un valor está o no. Se escribe con llaves, y la forma más común de usarlo es quitar repetidos de una lista:

```
descripciones = ["Mercado", "Pase de bus del mes", "Luz", "Farmacia",
                 "Cine", "Mercado", "Internet", "Mercado", "Taxi",
                 "Agua", "Libro", "Café"]
print(len(descripciones), len(set(descripciones)))
```

```
12 10
```

Hay 12 descripciones y 10 distintas: `Mercado` se repite tres veces. Al armar un conjunto, el orden se pierde (puede cambiar de una ejecución a otra), así que si lo quieres ordenado, `sorted(set(descripciones))`. Un detalle de escritura: `{}` vacías son un **diccionario**; el conjunto vacío se escribe `set()`.

Lo que hace especiales a los conjuntos son las operaciones, las mismas de la matemática de conjuntos. Con lo que se gastó en cada mes:

```
noviembre = {"Mercado", "Pase de bus del mes", "Luz", "Farmacia", "Cine", "Internet"}
diciembre = {"Mercado", "Taxi", "Agua", "Libro", "Café"}
print(len(noviembre | diciembre))
print(noviembre & diciembre)
print(sorted(noviembre - diciembre))
print(len(noviembre ^ diciembre))
```

```
10
{'Mercado'}
['Cine', 'Farmacia', 'Internet', 'Luz', 'Pase de bus del mes']
9
```

La **unión** (*union*) `|` junta todo sin repetir: 10 descripciones. La **intersección** (*intersection*) `&` deja lo que está en los dos: solo `Mercado`. La **diferencia** (*difference*) `-` deja lo que está en el primero y no en el segundo: cinco gastos de noviembre que no se repitieron en diciembre. La **diferencia simétrica** (*symmetric difference*) `^` deja lo que está en uno solo de los dos: nueve. Además, `a <= b` pregunta si `a` está contenido en `b`, y `x in conjunto` pregunta si un valor está; esa pregunta es tan rápida como buscar una clave de diccionario, porque un conjunto usa la misma tabla hash, solo que sin valores. Para agregar y quitar, `add` y `discard`; `remove` también quita, pero da `KeyError` si el valor no está.

*Diagrama: **Operaciones de conjuntos.** Dos círculos que se cruzan: las descripciones de noviembre a la izquierda y las de diciembre a la derecha. Solo en noviembre: Pase de bus, Luz, Farmacia, Cine e Internet. En los dos: Mercado. Solo en diciembre: Taxi, Agua, Libro y Café. A la derecha, las cuatro operaciones: unión `|` (10 distintas), intersección `&` (Mercado), diferencia `-` (los 5 solo de noviembre) y diferencia simétrica `^` (9, todos menos Mercado).* ([ver el diagrama](https://aaramirez.github.io/programacion-python/04-diccionarios-y-conjuntos.html#04-diagrama-4))

## Estructuras anidadas: una lista de diccionarios

> **Imagínalo así.** Un archivador de oficina tiene cajones, cada cajón tiene carpetas y cada carpeta tiene hojas. Para llegar a una hoja se dice, en orden: cajón, carpeta, hoja. Las colecciones de Python también se pueden meter unas dentro de otras, y se llega al dato con tantos corchetes como niveles haya.

Los doce gastos del registro son una **lista de diccionarios**: la lista pone los gastos en orden y cada diccionario dice qué es cada dato.

```
GASTOS = [
    {"fecha": "2026-11-03", "descripcion": "Mercado",
     "categoria": "comida", "monto": 42.30},
    {"fecha": "2026-11-05", "descripcion": "Pase de bus del mes",
     "categoria": "transporte", "monto": 25.00},
    # … los otros diez …
]
print(GASTOS[7]["descripcion"], GASTOS[7]["monto"])
```

Con los doce completos, el octavo (posición 7) imprime `Mercado 45.1`. Se llega al dato en dos pasos: `GASTOS[7]` elige el gasto por su posición, y `["monto"]` elige el dato por su clave. Esa forma, una lista de diccionarios con las mismas claves, es la manera en que casi todos los programas de Python representan **filas de una tabla**, y es también la forma del formato **JSON** (*JavaScript Object Notation*, «notación de objetos de JavaScript»), que verás en el [capítulo 9](https://aaramirez.github.io/programacion-python/09-archivos.html).

Las comprensiones y las funciones del capítulo 3 siguen valiendo, y con claves son más legibles. Los gastos de diciembre son `[g for g in GASTOS if g["fecha"].startswith("2026-12")]` y dan 5 gastos que suman `87.4`. El mes de cada gasto se obtiene con una rebanada del texto de la fecha, `g["fecha"][:7]`, y acumulando por mes en un diccionario salen `{'2026-11': 188.59, '2026-12': 87.4}`. El gasto mayor y el menor se encuentran con `max` y `min` y una clave: `max(GASTOS, key=lambda g: g["monto"])["descripcion"]` da `Mercado`, y con `min`, `Café`.

*Diagrama: **Una colección dentro de otra.** A la izquierda, `GASTOS` es una fila de doce cajas, de 0 a 11, y cada una contiene un diccionario. La caja 7 está resaltada: es el mercado del 2026-12-01 con monto 45.10, y se llega con `GASTOS[7]["monto"]`: primero la posición, después la clave. A la derecha, un diccionario de listas: `grupos["casa"]` es la lista `["Luz", "Internet", "Agua"]` y `grupos["casa"][1]` es `"Internet"`.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/04-diccionarios-y-conjuntos.html#04-diagrama-5))

Las estructuras pueden mezclarse como convenga: un diccionario cuyos valores son listas (`grupos`), o un diccionario de diccionarios, como el total por mes y por categoría: `tabla["2026-12"]` da `{'comida': 48.3, 'transporte': 6.4, 'casa': 14.2, 'ocio': 18.5}`. Para armarlo, `tabla.setdefault(mes, {})` devuelve el diccionario de ese mes, y si no existe, lo crea. Es el programa `05_anidadas.py`. Con mucho anidado, el código se vuelve difícil de leer; cuando los datos tienen una forma fija, una clase, en el [capítulo 6](https://aaramirez.github.io/programacion-python/06-clases-y-objetos.html), los describe mejor.

## Elegir la colección: lista, tupla, diccionario o conjunto

Ya conoces las cuatro colecciones principales de Python. Elegir entre ellas es preguntarse qué necesitas hacer con los datos:

| Colección | Se escribe | Orden | Cambia | Repetidos | Se busca por |
|---|---|---|---|---|---|
| lista | `[1, 2, 3]` | sí | sí | sí | posición |
| tupla | `(1, 2, 3)` | sí | no | sí | posición |
| diccionario | `{"a": 1}` | sí, el de inserción | sí | claves no | clave |
| conjunto | `{1, 2, 3}` | no | sí | no | pertenencia (`in`) |

La figura convierte la tabla en una secuencia de preguntas. ¿Buscas por un nombre? Diccionario. ¿Solo importa si algo está, sin repetidos? Conjunto. ¿Es un registro de valores que van juntos y no cambian? Tupla. Si no, una lista. En el registro: los montos de diciembre, una lista; un gasto aislado, una tupla o un diccionario; el total por categoría, un diccionario; las categorías usadas, un conjunto.

*Diagrama: **Elegir la colección.** Un árbol de decisión con cuatro salidas. ¿Buscas por un nombre (clave)? Sí: diccionario, como el total de cada categoría. No: ¿solo importa si está, sin repetir? Sí: conjunto, como las categorías usadas. No: ¿un registro que no cambia? Sí: tupla, como un gasto. No: lista, como los montos de diciembre.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/04-diccionarios-y-conjuntos.html#04-diagrama-6))

La razón más fuerte para elegir bien es la velocidad, y se puede medir. Buscar un valor en una lista obliga a compararlo con los elementos, uno por uno, hasta encontrarlo: con 100.000 elementos, el último exige 100.000 comparaciones. Buscar una clave en un diccionario o un valor en un conjunto calcula el hash y va a la ranura: una consulta, tenga el diccionario 10 elementos o 100.000. El programa `06_buscar_en_lista_o_diccionario.py` cuenta las comparaciones y mide el tiempo de mil búsquedas del último elemento. En el computador donde se escribió este capítulo, con 100.000 elementos, la lista tardó unos 0,85 segundos y el conjunto unos 0,00008: una diferencia de más de diez mil veces. Tu resultado será distinto, porque el tiempo depende de tu computador, pero la proporción es del mismo orden. La regla es **buscar por clave en lugar de recorrer todo**.

> **Laboratorio interactivo: Buscar en una lista frente a buscar en un diccionario: cuántos pasos da cada uno con 10, 1.000 y 100.000 elementos**
>
> Elige cuántos elementos hay y cuál buscas: el primero, el del medio, el último o uno que no está. El laboratorio dibuja cuánto de la lista recorre la búsqueda y cuánto del diccionario, y cuenta las comparaciones de la lista. «Medir con Python de verdad» corre Python en tu navegador y llena una tabla con las comparaciones y el tiempo de mil búsquedas en cada tamaño. Los tiempos cambian de un computador a otro.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/04-diccionarios-y-conjuntos.html#04-lab-2

### Práctica (en la terminal): Mide la búsqueda en tu computador

Vas a correr el programa que compara la lista con el diccionario y el conjunto. Necesitas Python 3.11 o más nuevo y la carpeta `gastos` ([gastos.zip](https://aaramirez.github.io/programacion-python/gastos.zip)), abierta en una terminal en su carpeta raíz.

```
# Windows
py cap04_diccionarios_y_conjuntos/06_buscar_en_lista_o_diccionario.py
py cap04_diccionarios_y_conjuntos/03_contar_y_agrupar.py

# macOS y Linux
python3 cap04_diccionarios_y_conjuntos/06_buscar_en_lista_o_diccionario.py
python3 cap04_diccionarios_y_conjuntos/03_contar_y_agrupar.py
```

1. Corre el primer programa y anota las comparaciones de la lista y los tiempos de las tres búsquedas.
2. Corre el segundo y busca los totales por categoría y la cuenta.
3. En `06_…py`, cambia `n = 100_000` por `n = 1_000_000` y vuelve a correrlo (puede tardar).

**Qué observar:** en el paso 1, la lista hace 10, 1.000 y 100.000 comparaciones, y su tiempo es miles de veces mayor que el del conjunto o el diccionario, que casi no se distinguen entre sí. En el paso 2 aparecen los totales (comida 129.25, casa 75.94…) y `Counter({'comida': 4, 'casa': 3, 'transporte': 2, 'ocio': 2, 'salud': 1})`. En el paso 3, el tiempo de la lista se multiplica por unos diez, y el del conjunto casi no cambia. Las cifras exactas dependen de tu máquina.

## Lo que te llevas

**Buscar por clave en lugar de recorrer todo.** Un diccionario guarda pares de clave y valor y encuentra cada valor por su clave, con una tabla hash. Se lee con corchetes, que dan `KeyError` si la clave falta, o con `get`, que devuelve un valor por defecto. Se recorre con `items()`. Para sumar y contar por categoría se usa `defaultdict(float)` y `Counter`. Un conjunto guarda valores únicos y responde `in` a la misma velocidad; con `|`, `&`, `-` y `^` compara grupos y con `set(lista)` quita repetidos. Una lista de diccionarios es una tabla de filas con nombre. Y la elección es una pregunta: ¿por nombre, diccionario; si está o no, conjunto; valores fijos juntos, tupla; muchos en orden, lista?

## Pruébate

### Pruébate

- **¿Qué da `topes["regalos"]` si la clave no existe, y qué da `topes.get("regalos")`?**
  Respuesta: Con corchetes, `KeyError: 'regalos'` y el programa se detiene. Con `get`, `None`, o el valor por defecto si se pasa un segundo argumento.
- **¿Por qué `totales[c] += monto` falla con un diccionario común la primera vez que aparece una categoría?**
  Respuesta: Porque `+=` primero lee `totales[c]`, y esa clave todavía no existe. Se resuelve con `if c not in totales`, con `get(c, 0)` o con un `defaultdict(float)`.
- **¿Qué diferencia hay entre `defaultdict(float)` y `Counter`?**
  Respuesta: `defaultdict(float)` crea cada clave nueva en `0.0` y sirve para acumular cualquier cosa, como montos. `Counter` está hecho para contar cuántas veces aparece cada valor y trae `most_common`.
- **¿Qué da `len(set([4, 4, 7, 7, 7]))`? ¿Y cómo se escribe un conjunto vacío?**
  Respuesta: Da 2, porque hay dos valores distintos. El conjunto vacío es `set()`, porque `{}` es un diccionario vacío.
- **Con `a = {1, 2, 3}` y `b = {3, 4}`, ¿qué dan `a & b`, `a | b` y `a - b`?**
  Respuesta: `{3}`, `{1, 2, 3, 4}` y `{1, 2}`.
- **Con `GASTOS` como lista de diccionarios, ¿qué hace `GASTOS[7]["monto"]`? ¿Y por qué no se puede escribir `GASTOS["monto"][7]`?**
  Respuesta: `GASTOS[7]` elige el gasto en la posición 7 y `["monto"]` su monto: 45.1. `GASTOS["monto"]` falla porque `GASTOS` es una lista, y una lista se indexa con números, no con textos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué los textos tienen un hash distinto en cada ejecución de Python, y qué ataque quiere evitar eso?
   Pista: busca «PYTHONHASHSEED» y «hash randomization».
2. ¿Qué pasa dentro de una tabla hash cuando dos claves distintas caen en la misma ranura?
   Pista: busca «colisión» y «direccionamiento abierto» (*open addressing*).
3. ¿Qué es un `frozenset` y para qué sirve un conjunto que no se puede cambiar?
   Pista: busca «frozenset» en la documentación de Python.
4. ¿Qué significa la notación O(1) y O(n) que se usa para comparar la búsqueda en diccionarios y en listas?
   Pista: busca «complejidad temporal» y la página «TimeComplexity» de la wiki de Python.

## Para saber más

### Para saber más

- [Estructuras de datos](https://docs.python.org/es/3/tutorial/datastructures.html) · el capítulo del tutorial oficial sobre diccionarios y conjuntos, en español
- [Tipos de mapeo y de conjunto](https://docs.python.org/es/3/library/stdtypes.html) · la referencia de dict y set en la biblioteca estándar, en español
- [El módulo collections](https://docs.python.org/es/3/library/collections.html) · defaultdict, Counter y otros contenedores, en español
- [Complejidad temporal de las operaciones](https://wiki.python.org/moin/TimeComplexity) · cuánto cuesta cada operación de cada colección, en inglés
