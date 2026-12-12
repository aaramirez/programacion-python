---
titulo: "Valores, tipos y cadenas en Python"
curso: "Programación en Python"
posicion: "Capítulo 02 de 11"
url: https://aaramirez.github.io/programacion-python/02-valores-tipos-y-cadenas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Valores, tipos y cadenas en Python

*El registro de gastos guarda dos clases de datos: montos, que son números, y descripciones, que son texto. Este capítulo enseña cómo los trata Python. Un entero puede tener los dígitos que quieras, pero 0.1 + 0.2 no da 0.3, y por eso el dinero se guarda con Decimal. Todo valor es un objeto, y una variable no es una caja sino una etiqueta que apunta a él. Una línea de texto como 2026-12-07,Café,comida,3.20 se parte, se corta con rebanadas y se convierte en un monto, y el reporte se escribe con f-strings. Y verás por qué una cadena nunca se modifica: cada operación crea una nueva.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-python/02-valores-tipos-y-cadenas.html.

En el capítulo 1 los gastos eran una lista de montos que ya venían como números. En un registro de verdad no es así: los datos llegan como **texto**, una línea por gasto, y hay que convertirlos a números antes de sumarlos y volver a darles formato al mostrarlos. Este capítulo resuelve ese viaje: de la línea `"2026-12-07,Café,comida,3.20"` al monto `3,20 USD` en un reporte. Para eso hace falta entender bien los materiales de Python: sus números, sus cadenas y la idea de que todo es un objeto.

Las ideas generales de las variables y los tipos están en [Fundamentos de programación](https://aaramirez.github.io/fundamentos-programacion/03-valores-y-variables.html). Aquí se ve lo propio de Python.

## Números: `int` sin límite de tamaño y `float`, división entera, resto y potencia

Python tiene dos tipos de número que usarás todo el tiempo. El **entero** (`int`, de *integer*) es un número sin parte decimal. A diferencia de otros lenguajes, **no tiene un tamaño máximo**: crece mientras haya memoria.

```
print(2 ** 100)
print(1_000_000 + 1)
```

```
1267650600228229401496703205376
1000001
```

El primer número tiene 31 dígitos, y Python lo calcula sin trucos. En lenguajes con enteros de tamaño fijo (de 32 o 64 bits) esa cuenta se desborda y da una respuesta equivocada o un error. Los guiones bajos de `1_000_000` no cuentan: son solo para que el ojo separe los miles.

El **decimal** de Python se llama `float` (de *floating point*, «punto flotante»): el número con parte decimal, que se escribe con punto, `45.10`. Un `float` ocupa 64 bits y guarda unos 15 a 17 dígitos significativos. La sección siguiente explica sus límites.

Las operaciones son las de siempre, con tres que conviene conocer:

| Operador | Qué hace | Ejemplo | Da |
|---|---|---|---|
| `+` `-` `*` | suma, resta, multiplicación | `6.40 + 3.20` | `9.600000000000001` |
| `/` | división, **siempre `float`** | `10 / 4` | `2.5` |
| `//` | **división entera**: cuántas veces cabe | `10 // 4` | `2` |
| `%` | **resto** de la división | `10 % 4` | `2` |
| `**` | potencia | `2 ** 10` | `1024` |

> **Imagínalo así.** Tres amigas se reparten una cuenta de 45,10 USD. Cada una pone una cantidad entera de centavos, y sobra lo que no se puede repartir. «Cuántos centavos le toca a cada una» es la división entera; «cuántos sobran» es el resto. La función `divmod` da las dos respuestas de una vez.

```
centavos = 4510
print(divmod(centavos, 3))
print(-7 // 2, -7 % 2)
print(round(2.5), round(3.5))
```

```
(1503, 1)
-4 1
2 4
```

Entre tres personas, 45,10 USD son 4.510 centavos: a cada una le tocan 1.503 centavos (15,03 USD) y sobra 1. Con números negativos, `//` redondea hacia abajo, no hacia cero: `-7 // 2` es `-4`, y el resto `-7 % 2` es `1`, de modo que siempre se cumple `a == (a // b) * b + a % b`. Y `round` redondea los empates al número par más cercano: 2,5 da 2, y 3,5 da 4. Esa regla evita que los redondeos inclinen los totales siempre hacia arriba. Estos cálculos están en `cap02_valores_tipos_y_cadenas/01_numeros.py`.

Un detalle útil: guardar el dinero en **centavos enteros** es una técnica clásica para esquivar los problemas de la sección siguiente. En este curso usaremos otra, `Decimal`, que escribe el monto tal cual se lee.

### En otros lenguajes

JavaScript tiene un solo tipo de número, un `float` de 64 bits, y por eso los enteros grandes pierden precisión; para tener enteros sin límite usa otro tipo, `BigInt`:

```
console.log(2 ** 100);    // 1.2676506002282294e+30
console.log(2n ** 100n);  // 1267650600228229401496703205376n
```

En Python, el `int` normal ya es de tamaño ilimitado, y el operador `//` hace la división entera que en JavaScript hay que escribir con `Math.floor(a / b)`.

## Por qué `0.1 + 0.2` no da exactamente `0.3`, y `decimal` para el dinero

Prueba esto, en cualquier editor de Python:

```
print(0.1 + 0.2)
print(0.1 + 0.2 == 0.3)
print(42.30 + 38.65)
```

```
0.30000000000000004
False
80.94999999999999
```

No es un error de Python: es la forma en que los computadores guardan los decimales, y le pasa a casi todos los lenguajes (JavaScript da el mismo `0.30000000000000004`). La última línea es del registro: los dos mercados de noviembre, 42,30 y 38,65 USD, suman 80,95 USD, y el `float` dice `80.94999999999999`.

> **Imagínalo así.** Intenta escribir un tercio en decimales: 0,333333… no termina nunca, y en un papel tienes que cortarlo en algún lugar. Una computadora guarda los números en **binario** (*binary*, base 2), y en binario el número 0,1 pasa lo mismo que el tercio en decimal: se escribiría 0,000110011001100… sin fin. Como el `float` tiene un espacio finito (53 dígitos binarios), guarda el número más cercano que cabe, que es casi 0,1 pero no exacto.

*Diagrama: **Lo que `0.1` guarda de verdad.** Arriba, una recta numérica con la zona cercana a 0,1 ampliada. Los números que un `float` puede guardar son marcas separadas; 0,1 cae entre dos marcas, y el `float` guarda la más cercana, `0.1000000000000000055511151231257827…`, un poco más grande. Abajo, la suma: `0.1` guarda un poco de más, `0.2` también, y su suma, `0.30000000000000004`, queda en una marca distinta de la que guarda `0.3`, así que `==` dice `False`. A la derecha, `Decimal("0.1")` guarda el 0,1 escrito en decimal, y la suma da `0.3` exacto.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/02-valores-tipos-y-cadenas.html#02-diagrama-1))

Puedes ver el valor que guarda un `float` si lo conviertes a `Decimal`, el tipo de Python para los decimales exactos. Está en el módulo `decimal`, que viene con Python y se trae con `import`:

```
from decimal import Decimal

print(Decimal(0.1))
print(Decimal("0.1") + Decimal("0.2"))
print(Decimal("42.30") + Decimal("38.65"))
```

```
0.1000000000000000055511151231257827021181583404541015625
0.3
80.95
```

Un `Decimal` guarda el número **como lo escribes**, en base diez, y por eso 42,30 + 38,65 da exactamente 80,95. Tres cosas para usarlo bien:

- Se crea **desde un texto**: `Decimal("42.30")`. Si lo creas desde un `float`, como en la primera línea, copias el error: `Decimal(0.1)` es el 0,1 inexacto de arriba.
- No se mezcla con `float`: `Decimal("1.1") + 1.1` da `TypeError: unsupported operand type(s) for +: 'decimal.Decimal' and 'float'`. Python te obliga a decidir. Sí se mezcla con `int`.
- Conserva los ceros: `Decimal("45.10")` se muestra como `45.10`, con los dos decimales que escribiste.

Por eso, desde el capítulo 6, el registro de gastos guarda cada monto como `Decimal`. La diferencia se nota en el total de los doce gastos:

```
gastos = ["42.30", "25.00", "31.75", "8.90", "12.00", "38.65",
          "29.99", "45.10", "6.40", "14.20", "18.50", "3.20"]
total_float, total_decimal = 0.0, Decimal("0")
for monto in gastos:
    total_float += float(monto)
    total_decimal += Decimal(monto)
print(total_float, total_decimal)
```

```
275.98999999999995 275.99
```

Los dos mercados de noviembre son solo una muestra: sumando los doce, el `float` arrastra una pequeña diferencia, y el `Decimal` da 275,99 USD, la cifra correcta. (Python 3.12 cambió `sum()` para que compense parte de ese error, así que `sum` de esos mismos montos convertidos a `float` ya da `275.99`, pero un bucle como el de arriba no. No conviene depender de eso: el resultado cambia con la versión.)

El `float` sigue siendo la elección correcta para mediciones y cálculos científicos, donde un error de una parte en mil billones no importa. Para dinero, que se cuenta en centavos exactos, se usa `Decimal`. Si comparas `float` entre sí, usa `math.isclose(a, b)` en lugar de `==`. Hay un caso más que muestra la diferencia: `round(2.675, 2)` da `2.67` con `float`, porque 2,675 no existe exacto en binario y el número guardado es un poco menor; `round(Decimal("2.675"), 2)` da `Decimal('2.68')`, porque el redondeo al par más cercano mira el 2,675 tal cual lo escribiste.

## Todo es un objeto: variables como etiquetas, `type()` e `id()`

En Python **todo valor es un objeto** (*object*): el número `45.10`, la cadena `"Café"`, la lista de gastos y hasta las funciones. Cada objeto tiene un **tipo** (*type*) que dice qué es y qué se puede hacer con él, y un **valor**. La función `type()` dice el tipo:

```
monto = 45.10
print(type(monto), type(7), type("Café"), type(True), type(None))
```

```
<class 'float'> <class 'int'> <class 'str'> <class 'bool'> <class 'NoneType'>
```

`str` es el tipo de las cadenas (de *string*), `bool` (*boolean*, «booleano») el de `True` y `False`, y `NoneType` el de `None`. Como todo es un objeto, hasta un número tiene **métodos** (*methods*), funciones que viven dentro de él y se llaman con un punto: `(45.10).is_integer()` pregunta si el `float` es un entero, y da `False`.

Lo más importante de esta sección es lo que significa una **variable**. En lenguajes como C, una variable es una caja que guarda el valor. En Python, una variable es una **etiqueta** (*name*, o *label*) que se pega a un objeto. El objeto vive por su cuenta, y la etiqueta solo dice dónde encontrarlo. Una asignación, `b = a`, no copia el objeto: pega **otra etiqueta** al mismo.

> **Imagínalo así.** Un frasco de la despensa con dos etiquetas: «azúcar» y «para el café». Es el mismo frasco. Si alguien vacía el frasco, vacía el de las dos etiquetas. Y si despegas «para el café» y la pegas a otro frasco, el de azúcar no se mueve.

```
a = 7
b = a
print(a is b)
b = b + 1
print(a, b, a is b)
```

```
True
7 8 False
```

`a is b` pregunta si las dos etiquetas están en **el mismo objeto**; es distinto de `a == b`, que pregunta si **valen lo mismo**. Después de `b = a`, `is` da `True`. La línea `b = b + 1` calcula un objeto nuevo, el 8, y pega `b` a él; el 7 y la etiqueta `a` no se enteran. La función `id()` da un número que identifica a cada objeto mientras existe (en CPython es su dirección en memoria), y por eso `a is b` equivale a `id(a) == id(b)`. El número cambia de una ejecución a otra, así que el texto no lo muestra: lo que sirve es la comparación.

*Diagrama: **Variables como etiquetas.** Dos paneles. Antes de `b = b + 1`: las etiquetas `a` y `b` apuntan, con flechas, al mismo objeto, un `int` de valor 7. Después de `b = b + 1`: `a` sigue apuntando al objeto 7 y `b` apunta a un objeto nuevo, un `int` de valor 8. Debajo, un tercer panel con una lista: `x` e `y` apuntan al mismo objeto `list`, y al agregarle un elemento con `y.append(3.20)` se ve cambiado desde las dos etiquetas.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/02-valores-tipos-y-cadenas.html#02-diagrama-2))

Por qué importa: con números y cadenas, que no se pueden cambiar por dentro, dos etiquetas en el mismo objeto no dan problemas. Con las listas, que sí cambian, sí: si `y = x` y cambias `y`, también cambia `x`. El [capítulo 3](https://aaramirez.github.io/programacion-python/03-listas-y-tuplas.html) lo trata con el nombre «copiar frente a compartir». Cómo se ligan los nombres a los valores en los lenguajes en general está en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html).

Python además es de **tipado dinámico** (*dynamic typing*): el tipo pertenece al objeto, no a la etiqueta. La misma etiqueta puede apuntar, en momentos distintos, a un `int` y a una cadena, y Python no se queja hasta que haces algo que ese objeto no sabe hacer, como `"2" + 2`. Para preguntar el tipo en un programa se usa `isinstance(monto, float)`, que da `True` o `False`. Los sistemas de tipos en general están en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html). El programa de esta sección es `cap02_valores_tipos_y_cadenas/03_etiquetas.py`.

> **Laboratorio interactivo: Visualizador de etiquetas: ejecuta línea por línea y mira a qué objeto apunta cada nombre**
>
> Elige uno de los cuatro programas y avanza con «Siguiente línea». A la izquierda, el código con la línea que se acaba de ejecutar; en el centro, las etiquetas (los nombres) y a la derecha los objetos, unidos por flechas. Mira qué pasa con `b = b + 1` frente a `y.append(3.20)`: en uno nace un objeto nuevo y en el otro cambia el mismo objeto. Abajo, un editor con el mismo programa y una línea final que pregunta `is` en Python de verdad.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/02-valores-tipos-y-cadenas.html#02-lab-1

### Práctica (en el navegador): Compara `float` y `Decimal` con los dos mercados

Vuelve a la sección «Por qué `0.1 + 0.2` no da exactamente `0.3`, y `decimal` para el dinero» y compruébala. Usa el editor del laboratorio «Visualizador de etiquetas», justo arriba. Borra el programa que trae (o pulsa «Restaurar» al terminar).

1. Escribe estas tres líneas y ejecuta: `print(42.30 + 38.65)`, `print(0.1 * 3)` y `print(0.1 + 0.2 + 0.3 == 0.6)`.
2. Borra todo y escribe: `from decimal import Decimal`, `print(Decimal("42.30") + Decimal("38.65"))` y `print(Decimal(42.30) + Decimal(38.65))`. Ejecuta.
3. Agrega la línea `print(Decimal("42.30") + 38.65)` y ejecuta otra vez.

**Qué observar:** en el paso 1 salen `80.94999999999999`, `0.30000000000000004` y `False`: tres resultados que una calculadora no daría. En el paso 2, la primera línea da `80.95` y la segunda da un número con muchísimos decimales: crear el `Decimal` desde un `float` copia el error. En el paso 3, Python se detiene con `TypeError`: no deja mezclar `Decimal` y `float` sin que lo decidas.

## Convertir entre tipos: `int()`, `float()`, `str()` y `bool()`

Python **no convierte solo** entre tipos distintos cuando eso sería ambiguo. Si le pides `"2" + 2`, se detiene con `TypeError: can only concatenate str (not "int") to str`: no sabe si querías el texto `"22"` o el número 4. Para convertir tienes que decirlo, con una función que lleva el nombre del tipo:

```
print(int("42"), int(3.9), int(-3.9))
print(float("12.50"), float(3))
print(str(45.10), str(True), str(None))
print(bool(0), bool(""), bool("0"), bool("False"), bool([0]))
```

```
42 3 -3
12.5 3.0
45.1 True None
False False True True True
```

Cuatro cosas para recordar:

- `int()` **trunca**: corta la parte decimal sin redondear (`int(3.9)` es 3 y `int(-3.9)` es -3). Para redondear está `round()`.
- `int()` y `float()` aceptan texto con espacios alrededor, pero solo si el texto **es** un número escrito a la manera de Python. Con otra cosa, se detienen con `ValueError`:

```
print(float("12.50".replace(",", ".")))
print(float("12,50"))
```

```
12.5
ValueError: could not convert string to float: '12,50'
```

- Un monto escrito a la española, `"12,50"`, no es un número para Python, porque el separador decimal es el punto. Hay que cambiar la coma por un punto, con un método de cadenas que verás enseguida. `float("doce")` da el mismo error, y `int("3.9")`, también.
- `bool()` sigue las reglas del capítulo 1: lo vacío y el cero dan `False`. Un detalle que sorprende: `bool("False")` es `True`, porque la cadena no está vacía. Convertir texto a booleano con `bool()` casi nunca es lo que se quiere.

*Diagrama: **Las cuatro conversiones.** Cuatro cajas, una por tipo: `int`, `float`, `str` y `bool`. Entre ellas, flechas rotuladas con la función que convierte: `float(3)` da `3.0`, `int(3.9)` da `3` (trunca), `str(45.10)` da `"45.1"`, `float("12.50")` da `12.5`, `int("42")` da `42`, y `bool(x)` da `False` para el cero y lo vacío y `True` para lo demás. En rojo, las conversiones que fallan con `ValueError`: `float("12,50")`, `float("doce")` y `int("3.9")`.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/02-valores-tipos-y-cadenas.html#02-diagrama-3))

Esto importa porque todo lo que entra a un programa desde afuera llega como **texto**: lo que el usuario escribe, las líneas de un archivo, los campos de una página web. La función `input()` devuelve siempre una cadena, aunque la persona haya escrito un número. Convertir esos textos a números, y avisar bien cuando no se puede, es la mitad del trabajo del registro de gastos: los capítulos 9 y 10 lo hacen completo. Las conversiones de esta sección están en `cap02_valores_tipos_y_cadenas/04_conversiones.py`.

## Cadenas: comillas simples, dobles y triples, índices y rebanadas

Una **cadena** (*string*, `str`) es una secuencia de caracteres, y en Python 3 los caracteres son de **Unicode**, el estándar que incluye las tildes, la eñe y los alfabetos de todo el mundo: `len("Café")` es 4, no 5. Se escribe entre comillas, simples o dobles, indistintamente:

```
simple = 'Pase de bus del mes'
doble = "Mercado de la esquina"
triple = """Dos renglones:
el segundo."""
print("Dijo \"hola\" y 'adiós'", "col1\tcol2", r"C:\nuevo")
```

```
Dijo "hola" y 'adiós' col1	col2 C:\nuevo
```

Las **comillas triples** permiten un texto de varios renglones. La **barra invertida** inicia una secuencia especial: `\"` es una comilla, `\n` un salto de línea y `\t` un tabulador. Con una `r` delante, `r"C:\nuevo"` (*raw*, «crudo»), la barra se toma tal cual: útil para rutas de Windows. Lo normal es elegir las comillas que no choquen con el contenido: si el texto lleva una comilla doble, se encierra entre simples.

Como todas las secuencias de Python, una cadena se lee por posición: el primer carácter está en la **posición 0**, y las posiciones negativas cuentan desde el final (`-1` es el último). Con **dos puntos** entre corchetes se corta una **rebanada** (*slice*): `texto[inicio:fin]` toma desde `inicio` hasta **antes** de `fin`:

```
linea = "2026-12-07,Café,comida,3.20"
print(linea[0], linea[-1])
print(linea[:4], linea[5:7], linea[8:10])
print(linea[11:15], linea[-4:])
print(linea[::-1])
```

```
2 0
2026 12 07
Café 3.20
02.3,adimoc,éfaC,70-21-6202
```

Mira el segundo renglón. `linea[:4]` son los cuatro primeros caracteres, el año; `linea[5:7]`, las posiciones 5 y 6, el mes; `linea[8:10]`, el día. El número del final **no se incluye**, así que `fin - inicio` es el largo de la rebanada. Si omites el inicio, es 0; si omites el fin, es el largo. Con un tercer número, `[inicio:fin:paso]`, avanza de a `paso`, y un paso negativo recorre al revés (`[::-1]` invierte el texto). Una rebanada que se sale del texto no da error: `"texto"[10:20]` es la cadena vacía. Pedir **un** carácter fuera del texto sí: `"texto"[10]` da `IndexError: string index out of range`. Las comillas y las rebanadas están en `cap02_valores_tipos_y_cadenas/05_cadenas.py`.

> **Imagínalo así.** Los números de una rebanada son cortes con tijera entre los caracteres, no los caracteres mismos. Imagina una tira de papel con letras: el corte 0 está antes de la primera, y el corte 4 queda entre la cuarta y la quinta. `[:4]` es lo que queda a la izquierda del corte 4, y `[5:7]`, lo que queda entre el corte 5 y el 7.

*Diagrama: **La regla de índices.** La fecha `"2026-12-07"` como una fila de diez cajas, con una letra o un dígito cada una. Encima de cada caja, su posición positiva, de 0 a 9; debajo, su posición negativa, de -10 a -1. Tres corchetes de colores marcan rebanadas: `[:4]` toma `2026`, `[5:7]` toma `12` y `[8:]` toma `07`. Una flecha muestra `[-2:]`, que toma `07` desde el final. Al pie: `[inicio:fin]` incluye el inicio y no incluye el fin; `fin - inicio` es el largo.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/02-valores-tipos-y-cadenas.html#02-diagrama-4))

> **Laboratorio interactivo: Regla de índices: mueve los extremos de una rebanada y mira qué parte del texto queda**
>
> Elige un texto y mueve los deslizadores de inicio, fin y paso. Cada caracter aparece en su caja, con su posición positiva arriba y la negativa abajo; los que entran en la rebanada se pintan, y debajo ves la expresión `texto[inicio:fin:paso]` y su resultado. Con las casillas puedes dejar el inicio o el fin vacíos, y con valores negativos o paso negativo ves cómo Python cuenta desde el final. Abajo, un editor con la misma expresión: al ejecutarlo, Python calcula la rebanada de verdad y el laboratorio compara.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/02-valores-tipos-y-cadenas.html#02-lab-2

## Métodos útiles: `upper`, `strip`, `replace`, `split`, `join`

Una cadena es un objeto, y los objetos tienen métodos. Los de las cadenas son decenas, y los que más usarás se aprenden jugando con una línea del registro:

```
linea = "2026-12-07,Café,comida,3.20"
print(linea.split(","))
print("  Mercado \n".strip(), "|", "mercado".upper(), "|", "12,50".replace(",", "."))
print("-".join(["2026", "12", "07"]))
```

```
['2026-12-07', 'Café', 'comida', '3.20']
Mercado | MERCADO | 12.50
2026-12-07
```

- **`split(separador)`** parte una cadena en una **lista** de cadenas por cada separador: es lo que convierte la línea de texto en sus cuatro campos. Sin argumento, parte por cualquier hueco en blanco y descarta los vacíos: `"Pan y leche".split()` da `['Pan', 'y', 'leche']`.
- **`strip()`** quita los espacios y saltos de línea del principio y del final (`lstrip` solo del principio, `rstrip` solo del final). Es lo primero que se hace con una línea leída de un archivo.
- **`upper()`**, **`lower()`**, **`capitalize()`** y **`title()`** cambian las mayúsculas. Sirven para comparar sin que importe cómo se escribió: `categoria.lower() == "comida"`.
- **`replace(viejo, nuevo)`** cambia todas las apariciones de un texto por otro: `"12,50".replace(",", ".")` da `"12.50"`, lo que hace falta antes de `float()`.
- **`join(lista)`** hace lo contrario de `split`: une las cadenas de una lista, poniendo entre ellas la cadena sobre la que se llama (`"-".join([...])`). La sintaxis sorprende, porque el separador va primero, pero es la forma de armar un texto largo de a poco.
- Para buscar: `startswith("2026")`, `endswith(...)`, `find("comida")` (da la posición, o `-1` si no está), `count(",")` y el operador `in`: `"comida" in linea` da `True`.

Los métodos que **buscan** o **cuentan** devuelven un resultado; los que **transforman** devuelven una cadena nueva. Ninguno cambia la original: la sección «Las cadenas no se modifican» vuelve sobre eso. Para ver todos los métodos de una cadena, escribe `dir("")` en el intérprete, y para leer qué hace uno, `help(str.split)`; la lista completa está en la [documentación de la biblioteca estándar](https://docs.python.org/es/3/library/stdtypes.html#string-methods). Los ejemplos de esta sección están en `cap02_valores_tipos_y_cadenas/06_metodos.py`.

## f-strings: mezclar texto y valores con formato

Armar frases con valores adentro es lo más común que hace un programa con el texto. Python tiene una forma directa: las **f-strings** (*formatted string literals*, cadenas con formato), que llevan una `f` antes de la comilla y ponen entre llaves lo que se quiere insertar:

```
descripcion = "Mercado"
monto = 45.10
print(f"{descripcion}: {monto} USD")
print(f"{descripcion}: {monto:.2f} USD")
print(f"{2 + 3} y {descripcion.upper()}")
```

```
Mercado: 45.1 USD
Mercado: 45.10 USD
5 y MERCADO
```

Dentro de las llaves va una **expresión** (*expression*) de Python, cualquiera: una variable, una cuenta, una llamada a un método. Y después de dos puntos va una **especificación de formato** (*format specification*) que dice cómo mostrarla: `{monto:.2f}` significa «con dos decimales fijos», por lo que `45.1` se muestra como `45.10`. La especificación tiene un pequeño lenguaje propio, y sus piezas van siempre en este orden, de izquierda a derecha:

| Pieza | Qué hace | Ejemplo | Muestra |
|---|---|---|---|
| relleno y alineación | `<` izquierda, `>` derecha, `^` centro; antes puede ir el carácter de relleno | `{"Pan":*>6}` | `***Pan` |
| signo | `+` muestra siempre el signo | `{45.1:+.2f}` | `+45.10` |
| ceros | `0` rellena con ceros a la izquierda | `{45.1:08.2f}` | `00045.10` |
| ancho | cuántos caracteres ocupa como mínimo | `{45.1:8.2f}` | ` 45.10` |
| separador de miles | `,` agrupa de a tres | `{1234.5:,.2f}` | `1,234.50` |
| precisión y tipo | `.2f` dos decimales fijos, `.1%` porcentaje | `{0.1748:.1%}` | `17.5%` |

*Diagrama: **Las piezas de una f-string.** La expresión `f"{monto:>12,.2f}"` desarmada: `monto` es el valor que se inserta; los dos puntos separan la especificación; `>` alinea a la derecha; `12` es el ancho mínimo; `,` pone separador de miles; `.2f` son dos decimales fijos. Debajo, tres resultados con el valor 1234.5: `{monto:.2f}` da `1234.50`; `{monto:,.2f}` da `1,234.50`; `{monto:>12,.2f}` da ` 1,234.50`, con espacios a la izquierda hasta completar doce caracteres.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/02-valores-tipos-y-cadenas.html#02-diagrama-5))

Con esto ya se arma el reporte del registro. El monto se alinea a la derecha para que las columnas queden alineadas. Y falta un detalle: Python escribe `1,234.50`, con coma de miles y punto decimal; en español, y en el texto de este curso, se escribe `1.234,50 USD`. La función `formatear` del registro resuelve eso: da formato a la americana y después **intercambia** la coma y el punto, pasando por un carácter temporal:

```
def formatear(monto):
    texto = f"{monto:,.2f}"
    return texto.replace(",", "_").replace(".", ",").replace("_", ".") + " USD"

print(formatear(Decimal("1234.5")))
print(formatear(Decimal("45.10")))
```

```
1.234,50 USD
45,10 USD
```

Se usa un `_` temporal porque si se cambiara primero la coma por un punto, el segundo `replace` ya no podría distinguir cuáles puntos eran los originales. Otras formas, como el módulo `locale`, dependen de la configuración del sistema, y por eso el registro usa esta, que da el mismo resultado en cualquier máquina. Las llaves se escriben dobles para mostrarlas: `f"{{llaves}}"` da `{llaves}`. Y desde Python 3.8 existe `f"{monto = }"`, que muestra el nombre y el valor (`monto = Decimal('45.10')`): útil para depurar. Una precaución de compatibilidad: dentro de las llaves de una f-string, el código de este curso nunca usa el mismo tipo de comillas que la rodea, porque eso solo funciona desde Python 3.12 y el curso corre desde la 3.11. Los formatos de esta sección están en `cap02_valores_tipos_y_cadenas/07_formato.py`.

> **Laboratorio interactivo: Formateador: cambia el patrón de una f-string y ve el monto con decimales, separadores y moneda**
>
> Elige un monto, y arma la especificación con los controles: alineación y ancho, separador de miles, decimales y tipo. Arriba se muestra la f-string completa, y debajo, el resultado entre corchetes para que veas los espacios. La casilla «Estilo español» intercambia coma y punto y agrega « USD», como hace `formatear`. Con montos como 0.075 y 1234.5 puedes ver la diferencia entre `float` y `Decimal` al redondear. Abajo, un editor con la misma f-string: al ejecutarlo, Python da formato de verdad y el laboratorio compara.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/02-valores-tipos-y-cadenas.html#02-lab-3

### Práctica (en el navegador): Arma el reporte de un gasto con una f-string

Vas a usar el editor del laboratorio «Formateador», en esta misma página. Borra su programa y escribe uno nuevo.

1. Escribe estas líneas: `from decimal import Decimal`, `descripcion = "Mercado"`, `monto = Decimal("1234.5")`, y `print(f"{descripcion:<12}{monto:>12,.2f}")`. Ejecuta.
2. Cambia el `<12` por `>12` y el `.2f` por `.0f`. Ejecuta de nuevo.
3. Pega la función `formatear` de esta sección antes del `print`, y cambia la última línea por `print(f"{descripcion:<12}{formatear(monto):>14}")`.

**Qué observar:** en el paso 1 sale `Mercado 1,234.50`: el nombre a la izquierda y el monto en las últimas doce columnas. En el paso 2 el nombre pasa a la derecha y el monto pierde los decimales: sale `1,234` y no `1,235`, porque el empate (`.5`) se redondea al par. En el paso 3 el monto sale como `1.234,50 USD`, ya en formato español, alineado en catorce columnas.

## Las cadenas no se modifican: se crea una nueva

Una cadena es **inmutable** (*immutable*): una vez creada, no se puede cambiar ni una letra. Intentarlo falla:

```
descripcion = "mercado"
descripcion[0] = "M"
```

```
TypeError: 'str' object does not support item assignment
```

Todos los métodos de las cadenas respetan esa regla: **devuelven una cadena nueva** y dejan la original intacta. Un error muy común de quien llega de otro lenguaje es llamar a un método y olvidarse de guardar el resultado:

```
descripcion = "mercado"
descripcion.upper()
print(descripcion)
descripcion = descripcion.upper()
print(descripcion)
```

```
mercado
MERCADO
```

La segunda línea calculó `"MERCADO"` y la tiró: nadie le pegó una etiqueta. En la cuarta, la etiqueta `descripcion` se mueve al objeto nuevo. Y si otra etiqueta apuntaba a la cadena vieja, sigue con ella: `copia = descripcion` antes de `descripcion += " DE LA ESQUINA"` deja `copia` con la versión sin cambios. Con la regla de la sección «Todo es un objeto», la historia es consistente: `+=` no «agrega al final» de la cadena, crea una cadena más larga y mueve la etiqueta.

*Diagrama: **Una cadena no se modifica.** A la izquierda, `descripcion = "mercado"`: la etiqueta `descripcion` apunta a un objeto `str` con `mercado`. En el centro, `descripcion.upper()` sin guardar el resultado: nace un objeto nuevo, `MERCADO`, sin ninguna etiqueta, y la etiqueta sigue en `mercado`. A la derecha, `descripcion = descripcion.upper()`: la etiqueta se pega al objeto nuevo y el viejo queda sin etiquetas. Abajo, el intento `descripcion[0] = "M"`, que Python rechaza con `TypeError`.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/02-valores-tipos-y-cadenas.html#02-diagrama-6))

Esto tiene un efecto práctico: armar un texto largo pegando cadenas una por una crea muchos objetos intermedios. Para armarlo de a poco, junta las partes en una lista y úsalas con `join` al final:

```
partes = []
for palabra in ["Pase", "de", "bus"]:
    partes.append(palabra)
print(" ".join(partes))
```

```
Pase de bus
```

Por eso es raro que una cadena cambie «por dentro», y esa propiedad la hace segura: dos etiquetas pueden compartir la misma cadena sin que una sorprenda a la otra. Lo mismo pasa con los números. Las listas, en cambio, sí cambian, y por eso el capítulo siguiente tiene una sección sobre compartir y copiar. El programa de esta sección es `cap02_valores_tipos_y_cadenas/08_cadenas_no_cambian.py`.

### Práctica (en la terminal): Corre el reporte de diciembre en tu computador

Necesitas Python 3.11 o más nuevo y el proyecto del curso ([gastos.zip](https://aaramirez.github.io/programacion-python/gastos.zip)), con una terminal abierta en la carpeta `gastos`.

```
# Windows
py cap02_valores_tipos_y_cadenas/09_reporte.py
py cap02_valores_tipos_y_cadenas/02_coma_flotante.py

# macOS y Linux
python3 cap02_valores_tipos_y_cadenas/09_reporte.py
python3 cap02_valores_tipos_y_cadenas/02_coma_flotante.py
```

1. Corre el primer programa: imprime los cinco gastos de diciembre en una tabla.
2. Abre `09_reporte.py` en un editor de texto y cambia el `3.20` de la última línea de texto (la del café) por `tres`. Guarda y vuelve a correrlo.
3. Vuelve a poner `3.20`. Corre el segundo programa y compara sus líneas con la sección sobre `float` y `Decimal`.

**Qué observar:** el primero termina con `Total` y `87,40 USD`, en la misma columna que los montos. Con `tres`, el programa imprime los primeros cuatro gastos y se detiene con `decimal.InvalidOperation`: `Decimal` no acepta un texto que no es un número, igual que `float`. El mensaje no le sirve a quien usa el programa: el capítulo 10 enseña a atraparlo y a avisar con una frase clara. El segundo programa muestra `0.30000000000000004` y `False`, luego `0.3` y `True` con `Decimal`.

## Lo que te llevas

**Separar los datos de su presentación: calcular con números y dar formato al final.** Los datos llegan como texto, se convierten a números exactos (`Decimal` para el dinero, `int` para las cuentas), se calcula con ellos y solo al final se convierten otra vez a texto con una f-string. En el camino, hay que recordar cuatro cosas de Python. Un `int` no tiene límite, pero un `float` guarda un valor cercano, no exacto: `0.1 + 0.2` da `0.30000000000000004`. Todo es un objeto y las variables son etiquetas que apuntan a él, así que `b = a` no copia nada. Las conversiones se piden con `int()`, `float()`, `str()` y `bool()`, y fallan con `ValueError` si el texto no es un número. Y las cadenas se cortan con rebanadas (`[inicio:fin]`, sin incluir el fin), se transforman con métodos como `split`, `strip`, `replace` y `join`, y nunca se modifican: cada operación devuelve una cadena nueva.

## Pruébate

### Pruébate

- **¿Qué da `7 // 2`, qué `7 % 2` y qué `7 / 2`?**
  Respuesta: `7 // 2` es 3 (la división entera), `7 % 2` es 1 (el resto) y `7 / 2` es 3.5, porque `/` siempre da `float`.
- **¿Por qué `0.1 + 0.2` no da `0.3` y qué tipo se usa para el dinero?**
  Respuesta: Porque un `float` guarda el número binario más cercano a 0,1, que no es exacto, y la suma arrastra el error. Para dinero se usa `Decimal`, creado desde texto: `Decimal("0.1")`.
- **Después de `a = [1, 2]` y `b = a`, ¿`a is b` es verdadero? ¿Y `a == b`?**
  Respuesta: Los dos son verdaderos: `b = a` pega otra etiqueta al mismo objeto, así que son el mismo objeto y además valen lo mismo.
- **¿Qué da `int(3.9)` y qué `int("3.9")`?**
  Respuesta: `int(3.9)` da 3, porque trunca. `int("3.9")` da `ValueError`: el texto `"3.9"` no es un entero escrito como Python lo pide.
- **Con `linea = "2026-12-07,Café,comida,3.20"`, ¿qué da `linea[5:7]` y qué `linea[-4:]`?**
  Respuesta: `linea[5:7]` da `"12"` (las posiciones 5 y 6, sin incluir la 7) y `linea[-4:]` da `"3.20"`, los cuatro últimos caracteres.
- **¿Qué muestra `print(f"{3.2:>8.2f}")`?**
  Respuesta: Muestra ` 3.20`: el número con dos decimales, alineado a la derecha en ocho caracteres, con cuatro espacios a la izquierda.
- **¿Por qué `descripcion.strip()` solo, en una línea, no cambia `descripcion`?**
  Respuesta: Porque las cadenas no se modifican: `strip()` devuelve una cadena nueva. Hay que guardarla: `descripcion = descripcion.strip()`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el estándar IEEE 754 y cómo reparte sus 64 bits un `float` entre signo, exponente y mantisa?
   Pista: busca «IEEE 754 double precision» y la sección «Floating Point Arithmetic» del tutorial de Python.
2. ¿Qué es Unicode, y en qué se diferencian UTF-8 y UTF-16?
   Pista: busca «Unicode HOWTO» en la documentación de Python y «UTF-8».
3. ¿Por qué Python reutiliza el mismo objeto para los enteros chicos, como el 7, y qué problema da usar `is` para comparar números?
   Pista: busca «CPython small integer cache» y por qué `is` y `==` no son lo mismo.
4. ¿Qué otros modos de redondeo ofrece el módulo `decimal`, además del que usa `round`?
   Pista: busca «ROUND_HALF_UP» y «ROUND_DOWN» en la documentación de `decimal`.
5. ¿En qué se parecen las f-strings de Python y los *template literals* de JavaScript, y en qué se diferencian?
   Pista: busca «template literals» de JavaScript y compáralos con las f-strings.
6. ¿Qué otras formas de dar formato a un texto tiene Python además de las f-strings, y cuándo conviene cada una?
   Pista: busca «str.format» y el formato con `%` en la documentación de `str`.

## Para saber más

### Para saber más

- [Aritmética de punto flotante: problemas y limitaciones](https://docs.python.org/es/3/tutorial/floatingpoint.html) · el capítulo del tutorial oficial que explica por qué 0.1 + 0.2 da lo que da, en español
- [El módulo decimal](https://docs.python.org/es/3/library/decimal.html) · aritmética decimal exacta en la biblioteca estándar, en español
- [Mini lenguaje de especificación de formato](https://docs.python.org/es/3/library/string.html#format-specification-mini-language) · todas las piezas de {monto:>12,.2f}, en español
- [Métodos de las cadenas](https://docs.python.org/es/3/library/stdtypes.html#string-methods) · la lista completa de str, en español
- [Python Tutor](https://pythontutor.com/) · el visualizador gratuito y sin registro que dibuja las variables como etiquetas con flechas, en inglés
