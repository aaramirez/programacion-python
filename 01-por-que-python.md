---
titulo: "Por qué Python y cómo se escribe"
curso: "Programación en Python"
posicion: "Capítulo 01 de 11"
url: https://aaramirez.github.io/programacion-python/01-por-que-python.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Por qué Python y cómo se escribe

*Tus gastos de diciembre caben en una lista de cinco números, y Python los suma, los cuenta y los resume en tres líneas. Este capítulo empieza por ese registro de gastos: de dónde viene el lenguaje, dónde corre (en esta página, en tu computador y en un cuaderno de Jupyter) y cómo se escriben en él las condiciones, los bucles y las funciones que ya conoces. Verás lo que hace distinto a Python: los bloques se marcan con sangría y no con llaves, casi todo valor cuenta como verdadero o falso, y una función puede recibir sus argumentos por posición o por nombre.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-python/01-por-que-python.html.

Este curso resuelve un problema pequeño y cotidiano: llevar el registro de **tus** gastos. Empieza con lo mínimo, cinco montos de diciembre en una lista, y termina con un programa de varios archivos que lee y guarda datos, avisa de los errores y tiene sus pruebas. En este primer capítulo hace falta solo una cosa: poder escribir esos cinco montos y sumarlos. Para eso necesitas conocer el lenguaje en el que lo harás.

Si ya hiciste [Fundamentos de programación](https://aaramirez.github.io/fundamentos-programacion/), conoces las ideas: variable, condición, bucle, función. Aquí no se explican otra vez. Se muestran **a la manera de Python**, y eso es lo que cambia de un lenguaje a otro.

## Python (1991, Guido van Rossum): un lenguaje pensado para leerse

En diciembre de 1989, un programador neerlandés llamado Guido van Rossum, que trabajaba en el CWI (*Centrum Wiskunde & Informatica*, el instituto nacional de matemática e informática de los Países Bajos), empezó a escribir un lenguaje nuevo. Venía de trabajar con un lenguaje de enseñanza llamado ABC (no es una sigla: es el nombre del lenguaje), y de ahí tomó ideas que siguen en Python: la sangría para agrupar las instrucciones y los tipos de datos de alto nivel, como las listas. El nombre no viene de la serpiente: Van Rossum leía por entonces los guiones de *Monty Python's Flying Circus*, una serie cómica de la BBC (*British Broadcasting Corporation*, la televisión pública británica), y quería un nombre corto, único y un poco misterioso.

> **Imagínalo así.** Una receta bien escrita se lee de corrido: «bate los huevos, agrega la harina, hornea». Otra puede estar llena de abreviaturas y paréntesis que solo entiende quien la escribió. Python intenta ser la primera: un programa que se pueda leer casi como se lee una receta, para que la persona que lo abre dentro de seis meses (a veces, tú) entienda qué hace sin descifrarlo.

La primera versión pública, la 0.9.0, salió en febrero de 1991. Python 2.0 llegó en octubre de 2000. Python 3.0, en diciembre de 2008, corrigió decisiones de diseño viejas y por eso **no era compatible** con los programas de Python 2: pasó más de una década antes de que la comunidad completara el cambio. El 1 de enero de 2020 se cerró la rama 2.7 y Python 2 dejó de recibir arreglos. En este curso, Python significa Python 3.

*Diagrama: **Python en el tiempo.** Una línea de tiempo con escala lineal, de 1989 a 2026. Arriba y abajo de la línea, los hitos: diciembre de 1989, Van Rossum empieza Python en el CWI; febrero de 1991, la versión 0.9.0; octubre de 2000, Python 2.0; diciembre de 2008, Python 3.0, que no es compatible con Python 2; 1 de enero de 2020, el fin de Python 2; octubre de 2025, Python 3.14; y octubre de 2026, Python 3.15 según el calendario oficial. Los hitos de 2025 y 2026 quedan casi juntos: la escala los pega.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/01-por-que-python.html#01-diagrama-1))

Hoy, en diciembre de 2026, Python sale en una versión nueva cada año, en octubre. Según el calendario oficial de desarrollo, la 3.14 salió en octubre de 2025 y la 3.15, en octubre de 2026, y cada versión tiene cinco años de soporte: dos de correcciones y tres solo de seguridad. Todo el código de este curso corre en **Python 3.11 o más nuevo**, y en esta página corre con Python 3.14.

¿Por qué importa que un lenguaje sea legible? Porque un programa se escribe una vez y se lee muchas veces. Esa idea está en el centro de Python y se nota en detalles que verás enseguida: las palabras `and`, `or` y `not` en lugar de símbolos, las listas con corchetes, los dos puntos que abren un bloque. Y por eso, como lenguaje, Python se volvió la puerta de entrada de la programación para muchas personas y la lengua común de la ciencia de datos, la automatización y buena parte de la inteligencia artificial. Cada curso de esos temas, [Ciencia de datos](https://aaramirez.github.io/ciencia-de-datos/temario.html) por ejemplo, empieza donde termina este.

## Dónde corre Python: en esta página (Pyodide), en tu computador y en un cuaderno de Jupyter

Un programa en Python es un archivo de texto. Para que haga algo, un programa llamado **intérprete** (*interpreter*) lo lee, lo traduce a instrucciones internas y las ejecuta una por una. El intérprete que casi todo el mundo usa se llama **CPython**, porque está escrito en C, y es el que descargas de python.org.

Hay tres lugares donde vas a ver correr Python, y en el curso usarás los tres.

**En esta página.** Los editores de los capítulos usan **Pyodide**, que es CPython compilado a **WebAssembly** (en español, «ensamblador web»), un formato que los navegadores ejecutan casi a la velocidad de un programa normal. No instalas nada: la primera vez que pulsas «Ejecutar», el navegador descarga Pyodide (unos segundos) y desde ahí el código corre dentro de tu pestaña. Nada de lo que escribes sale de tu computador. La versión de Pyodide de esta página trae Python 3.14.

**En tu computador.** Escribes un archivo `.py` y, en una terminal, le dices al intérprete que lo corra. Cambia el nombre del comando según el sistema: en Windows el lanzador se llama `py`, y en macOS y Linux, `python3`. Es la forma normal de usar Python en el trabajo, y desde el capítulo 8 la usarás todo el tiempo; el capítulo 8 explica cómo instalarlo.

**En un cuaderno de Jupyter.** Un **cuaderno** (*notebook*) mezcla texto y **celdas** (*cells*) de código; cada celda se envía a un **núcleo** (*kernel*) de Python que sigue vivo, y el resultado aparece debajo de la celda. Es la herramienta típica para explorar datos, y el proyecto se llama [Jupyter](https://jupyter.org/). Un cuaderno sirve para probar y explicar; un programa organizado en archivos, como el que construirás aquí, sirve para entregar y mantener.

*Diagrama: **Un lenguaje, tres lugares donde corre.** Tres columnas. En esta página: el editor del capítulo envía el código a Pyodide (Python compilado a WebAssembly) y la salida aparece en la misma página. En tu computador: un archivo `resumen.py` pasa al intérprete, que se llama con `py` o `python3`, y la salida sale en la terminal. En un cuaderno de Jupyter: una celda de código pasa al núcleo, un Python que espera celdas, y la salida aparece debajo de ella. Abajo, una franja común: en los tres casos el intérprete lee el código, lo traduce a instrucciones internas y las ejecuta.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/01-por-que-python.html#01-diagrama-2))

Los tres aceptan también una forma más corta de probar: el **intérprete interactivo** (*REPL*, de *read-eval-print loop*, «leer, evaluar, imprimir y repetir»), donde escribes una línea y Python responde de inmediato. En el texto lo verás escrito con `>>>`, que es el símbolo con el que Python invita a escribir:

```
>>> 45.10 + 6.40
51.5
>>> len("Café")
4
```

Eso es solo para leer: en los editores de la página se escribe el programa y se pulsa «Ejecutar», y se usa `print()` para ver un valor. Ahora, el primer programa del registro, con los cinco gastos de diciembre:

```
gastos = [45.10, 6.40, 14.20, 18.50, 3.20]
print("cuántos:", len(gastos))
print("total:", sum(gastos))
print("mayor:", max(gastos), "menor:", min(gastos))
print("promedio:", sum(gastos) / len(gastos))
```

```
cuántos: 5
total: 87.4
mayor: 45.1 menor: 3.2
promedio: 17.48
```

Las funciones `len`, `sum`, `max` y `min` ya vienen con Python, y trabajan sobre la lista completa. No hay un `import` ni una declaración del tipo de `gastos`. En el texto, como en el resto del curso, los montos se escriben a la española, «45,10 USD», y en el código, con punto: `45.10`.

### Práctica (en la terminal): Corre tu primer programa en Python desde la terminal

Necesitas Python 3.11 o más nuevo instalado (si no lo tienes, salta a la práctica del navegador, más abajo, y vuelve cuando termines el capítulo 8) y el proyecto del curso: descarga [gastos.zip](https://aaramirez.github.io/programacion-python/gastos.zip), descomprímelo y abre una terminal en la carpeta `gastos`.

```
# Windows
py --version
py cap01_por_que_python/01_lista_de_montos.py

# macOS y Linux
python3 --version
python3 cap01_por_que_python/01_lista_de_montos.py
```

1. Ejecuta la primera línea de tu sistema y anota la versión que imprime.
2. Ejecuta la segunda: corre el programa del texto.
3. Abre `cap01_por_que_python/01_lista_de_montos.py` en un editor de texto, cambia `3.20` por `103.20`, guarda y vuelve a correrlo.

**Qué observar:** la versión debe ser 3.11 o más nueva. El programa imprime las cuatro líneas del texto, con total 87.4. Después del cambio, el total sube a 187.4 y el mayor pasa a 103.2: el programa no cambió, cambió la lista. Si el comando no se reconoce, Python no está instalado todavía o la terminal no lo encuentra: el capítulo 8 lo resuelve.

## La sangría como sintaxis: bloques sin llaves

Casi todos los lenguajes agrupan las instrucciones con algún marcador: llaves en C, Java y JavaScript, `begin` y `end` en Pascal. Python agrupa con la **sangría** (*indentation*), los espacios al principio de la línea.

> **Imagínalo así.** Un índice de libro: el capítulo está en el margen izquierdo y sus secciones, un poco más adentro. Nadie dibuja llaves alrededor de «Sección 2.1»: se ve por dónde empieza cada línea. En Python, lo que está más adentro pertenece a la línea que tiene arriba, un nivel antes.

La regla es corta. Una línea que termina en **dos puntos** (`:`) abre un **bloque** (*block*): las líneas siguientes que llevan más sangría que ella son su cuerpo, y el bloque termina en la primera línea que vuelve a la sangría anterior. La guía de estilo de Python (el **PEP 8**, una propuesta de mejora de Python que verás más abajo) pide **cuatro espacios** por nivel. Mira el mismo programa con llaves y con sangría:

```
for (const monto of gastos) {
    if (monto > 20) {
        console.log("grande");
    }
    console.log("fin de vuelta");
}
console.log("listo");
```

```
for monto in gastos:
    if monto > 20:
        print("grande")
    print("fin de vuelta")
print("listo")
```

En JavaScript, las llaves marcan la estructura y la sangría es un adorno que ayuda a leer. En Python, la sangría **es** la estructura: si la cambias, cambias lo que hace el programa. Aquí `print("fin de vuelta")` está al nivel del `if`, así que corre en cada vuelta, grande o no, y `print("listo")` no tiene sangría: queda fuera del `for` y corre una vez, al final.

*Diagrama: **Llaves frente a sangría.** A la izquierda, el programa con llaves, como en JavaScript: las llaves dicen dónde empieza y termina cada bloque, y la sangría es solo para la persona. A la derecha, el mismo programa en Python con cada nivel de sangría pintado de un color: `for monto in gastos:` abre un bloque de nivel 1 (su cuerpo), `if monto > 20:` abre dentro un bloque de nivel 2 con `print("grande")`, `print("fin de vuelta")` vuelve al nivel 1 y `print("listo")`, sin sangría, queda fuera del `for`. Los dos puntos abren cada bloque.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/01-por-que-python.html#01-diagrama-3))

Hay un costo, y conviene verlo desde ahora. Python se detiene si la sangría no tiene sentido:

```
for monto in gastos:
print(monto)
```

```
IndentationError: expected an indented block after 'for' statement on line 1
```

Es un **error de sangría** (*IndentationError*): después de los dos puntos, Python esperaba un bloque más adentro y no lo encontró. Otro caso común: mezclar tabuladores con espacios en el mismo archivo, que Python rechaza con `TabError`. Por eso los editores de código suelen convertir la tecla Tab en cuatro espacios, y el editor de esta página lo hace también. Cómo leer un error en general está en [Fundamentos de programación](https://aaramirez.github.io/fundamentos-programacion/12-errores.html), y el capítulo 10 de este curso estudia los de Python.

## `if`, `while` y `for` a la manera de Python: recorrer elementos, no índices

Las condiciones y los bucles en general, qué son y cuándo usarlos, están en [Fundamentos de programación (condiciones)](https://aaramirez.github.io/fundamentos-programacion/04-condiciones.html) y en [bucles](https://aaramirez.github.io/fundamentos-programacion/05-bucles.html). Aquí solo hace falta ver cómo los escribe Python. Una condición con varios casos se escribe con `if`, `elif` (contracción de «else if») y `else`:

```
monto = 45.10
if monto > 100:
    categoria = "caro"
elif monto > 20:
    categoria = "medio"
else:
    categoria = "barato"
print(categoria)
```

```
medio
```

Sin paréntesis alrededor de la condición ni llaves. Las comparaciones se combinan con las palabras `and`, `or` y `not`, y Python admite escribirlas encadenadas, como en matemática: `0 < monto <= 100` significa «el monto es mayor que 0 y menor o igual que 100». La pertenencia se pregunta con `in`: `"comida" in categorias`.

El bucle `while` repite mientras una condición sea verdadera, igual que en cualquier lenguaje. Lo propio de Python está en `for`: **recorre los elementos de una colección**, no una cuenta de índices. Compara las dos formas de sumar los gastos:

```
gastos = [45.10, 6.40, 14.20, 18.50, 3.20]

total = 0
for monto in gastos:
    total += monto
print(round(total, 2))
```

```
total = 0
i = 0
while i < len(gastos):
    total += gastos[i]
    i += 1
print(round(total, 2))
```

```
87.4
87.4
```

El primero dice qué quieres: para cada monto de los gastos, súmalo. El segundo se encarga de la contabilidad: abrir un contador, compararlo con el largo, sumarle uno, no olvidarlo. Los dos dan 87,40 USD, pero el primero no tiene manera de equivocarse con un índice. Python dedica su `for` a la primera forma, y por eso la usarás casi siempre; cuando de verdad necesitas el número de posición, existe `enumerate`, del [capítulo 3](https://aaramirez.github.io/programacion-python/03-listas-y-tuplas.html). La función `round(total, 2)` redondea a dos decimales, y el operador `+=` es la forma corta de `total = total + monto`.

### En otros lenguajes

En JavaScript existe una forma parecida, `for (const monto of gastos)`, pero el estilo clásico, con índices, sigue siendo común:

```
let total = 0;
for (let i = 0; i < gastos.length; i++) {
  total += gastos[i];
}
```

Python tiene un `for` con índices solo de forma indirecta, con `range(len(gastos))`, y casi nunca hace falta.

> **Laboratorio interactivo: El mismo programa en pseudocódigo y en Python, lado a lado: cambia una línea y mira su pareja**
>
> A la izquierda, el programa escrito en pseudocódigo (como el de Fundamentos de programación); a la derecha, el mismo en Python. Cada fila de la izquierda tiene su pareja en la de la derecha: toca una fila y se resalta con su pareja, y debajo se explica qué cambia entre un lenguaje y otro. Con los tres controles cambias el programa: recorrer con `for` o con `while`, el umbral de «gasto grande» y si el `print` va dentro o fuera del bucle (en Python, eso es solo cuánta sangría lleva la línea). Pulsa «Ejecutar» para correr ese programa en Python de verdad y compara con lo que el laboratorio esperaba.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/01-por-que-python.html#01-lab-1

### Práctica (en el navegador): Rompe la sangría y mira qué cambia

Vas a usar el editor del laboratorio «El mismo programa en pseudocódigo y en Python», en esta misma página, con el programa en su forma original (pulsa «Restaurar» si ya lo cambiaste).

1. Pulsa «Ejecutar» y anota las dos líneas que imprime.
2. En el control del laboratorio, elige «dentro del bucle» y vuelve a ejecutar. Mira la sangría de las dos últimas líneas del programa.
3. Vuelve a elegir «fuera del bucle». En el editor, borra los cuatro espacios del principio de la línea `total += monto` y ejecuta otra vez.
4. Devuelve los cuatro espacios y cambia `grandes += 1` por `grandes = grandes + 1` sin tocar la sangría.

**Qué observar:** en el paso 1 salen `total: 87.4` y `grandes: 1`. En el paso 2, las mismas dos líneas se repiten cinco veces, una por vuelta, con un total que va creciendo: el `print` quedó dentro del bloque del `for`, y la única diferencia es la sangría. En el paso 3 aparece un `IndentationError` en la línea que perdió los espacios. En el paso 4 el resultado no cambia: `+=` y `= … +` hacen lo mismo con un número.

## Valores que cuentan como falsos: `0`, `""`, `None` y las colecciones vacías

En Python, un `if` no necesita una comparación: acepta cualquier valor y decide si lo trata como verdadero o falso. Python llama a esto el **valor de verdad** (*truthiness*) del valor. La regla es corta: **lo vacío y lo cero cuentan como falsos, y todo lo demás cuenta como verdadero**.

> **Imagínalo así.** Un buzón: si está vacío, no hay nada que revisar; si tiene algo, aunque sea un papel con un cero escrito, sí hay algo. El buzón no pregunta qué dice el papel, solo si hay papel. Python trata las colecciones igual.

Los valores falsos son `False`, el número cero (`0` y `0.0`), la cadena vacía `""`, la lista vacía `[]`, la tupla vacía `()`, el diccionario vacío `{}`, el conjunto vacío `set()` y `None`, un valor especial que significa «aquí no hay nada». Todo lo demás es verdadero, incluida la cadena `"0"` y la lista `[0]`: no están vacías.

*Diagrama: **Qué cuenta como falso.** A la izquierda, en rojo, los valores que no hacen entrar un `if`: `0`, `0.0`, `""`, `None`, `[]`, `()`, `{}` y `False` (también `Decimal("0")` y `set()`). A la derecha, en verde, los que sí entran: `45.10`, `-1`, `"hola"`, `True`, y las trampas `"0"`, `[0]` y `"False"`, que no están vacíos. Abajo, dos preguntas distintas con dos formas distintas: `if not gastos:` pregunta si la lista está vacía, e `if monto is None:` pregunta si no se escribió el monto.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/01-por-que-python.html#01-diagrama-4))

Esto permite escribir cosas que se leen casi en español:

```
gastos = []
if not gastos:
    print("Todavía no hay gastos")
```

```
Todavía no hay gastos
```

Se lee «si no hay gastos». (La lista completa de valores falsos y verdaderos está en `cap01_por_que_python/03_valores_falsos.py`.) El nombre `gastos` solo, sin comparar con nada, ya es una pregunta: ¿tiene algo? Y hay una trampa que conviene conocer. El número `0` es falso, así que `if monto:` trata un gasto de 0 USD igual que un gasto sin monto. Cuando la diferencia importa, se pregunta lo que de verdad se quiere saber: `if monto is None:` es verdadero solo para `None`. El operador `is` compara si es *el mismo objeto*, y para `None` es la forma preferida; el capítulo 2 lo explica. Un detalle de comparación con otros lenguajes: `None` es el «nada» de Python, el equivalente de `null` en JavaScript, y Python no tiene un segundo valor parecido a `undefined`.

## `def`: argumentos por posición y por nombre, valores por defecto, `*args` y `**kwargs`

Qué es una función y por qué se usan está en [Fundamentos de programación (funciones)](https://aaramirez.github.io/fundamentos-programacion/07-funciones.html). Python las define con `def`, los dos puntos y el cuerpo con sangría. Lo propio de Python es la libertad con que se pasan los **argumentos** (*arguments*, los valores que llegan) a los **parámetros** (*parameters*, los nombres con que la función los recibe).

```
def describir(monto, descripcion="gasto", categoria="comida"):
    return f"{descripcion} ({categoria}): {monto}"

print(describir(45.10))
print(describir(45.10, "Mercado"))
print(describir(6.40, categoria="transporte", descripcion="Taxi"))
```

```
gasto (comida): 45.1
Mercado (comida): 45.1
Taxi (transporte): 6.4
```

Tres formas de llamar a la misma función. En la primera solo llega el monto, y la función usa los **valores por defecto** (*default values*) de los otros dos parámetros. En la segunda, los argumentos van **por posición** (*positional*): el primero al primer parámetro, el segundo al segundo. En la tercera van **por nombre** (*keyword*): `categoria="transporte"`, y el orden ya no importa. Mezclar vale mientras los de posición vayan primero. La cadena que empieza con `f` es una f-string, que el capítulo 2 explica.

*Diagrama: **Cómo reparte Python los argumentos.** Arriba, la definición `def describir(monto, descripcion="gasto", categoria="comida")`, con cada parámetro pintado de un color. En medio, la llamada `describir(6.40, categoria="transporte")`: el `6.40` llega a `monto` por su posición, `categoria="transporte"` llega a `categoria` por su nombre, y `descripcion`, sin argumento, usa su valor por defecto, `"gasto"`. Abajo, dos casos más: `def sumar(*montos)` junta los argumentos de posición en una tupla y `def detalle(**campos)` junta los argumentos con nombre en un diccionario.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/01-por-que-python.html#01-diagrama-5))

A veces no sabes cuántos argumentos llegarán. Un parámetro con **un asterisco**, por convención `*args`, junta todos los argumentos de posición que sobran en una **tupla** (*tuple*, una colección que no cambia, del capítulo 3). Uno con **dos asteriscos**, `**kwargs` (del inglés *keyword arguments*), junta los de nombre en un **diccionario** (*dictionary*, del capítulo 4):

```
def sumar(*montos):
    return sum(montos)

def detalle(**campos):
    for nombre, valor in campos.items():
        print(nombre, "=", valor)

print(sumar(45.10, 6.40, 14.20))
detalle(fecha="2026-12-07", monto=3.20)
```

```
65.7
fecha = 2026-12-07
monto = 3.2
```

`sumar` acepta dos montos o veinte; `detalle` acepta los campos que quieras. Los nombres `args` y `kwargs` son costumbre, no regla: lo que cuenta son los asteriscos. En una llamada, el asterisco hace lo contrario: `sumar(*montos)` reparte una lista en argumentos sueltos. Los ejemplos de esta sección están en `cap01_por_que_python/04_argumentos.py`.

### Todo junto: la función `resumen`

El registro necesita una función que cuente los gastos, los sume y avise cuántos pasan de un umbral. Reúne un `for`, un `if` y un valor por defecto:

```
def resumen(gastos, umbral=20):
    total = 0
    grandes = 0
    for monto in gastos:
        total += monto
        if monto > umbral:
            grandes += 1
    print("gastos:", len(gastos))
    print("total:", round(total, 2))
    print("mayores que", umbral, ":", grandes)

resumen([45.10, 6.40, 14.20, 18.50, 3.20])
resumen([45.10, 6.40, 14.20, 18.50, 3.20], umbral=10)
```

```
gastos: 5
total: 87.4
mayores que 20 : 1
gastos: 5
total: 87.4
mayores que 10 : 3
```

Es el programa `cap01_por_que_python/02_resumen.py` del proyecto.

### La trampa del valor por defecto mutable

Los valores por defecto tienen una trampa famosa. Imagina una función que agrega un monto a una lista y devuelve la lista:

```
def agregar(monto, lista=[]):
    lista.append(monto)
    return lista

print(agregar(45.10))
print(agregar(6.40))
```

```
[45.1]
[45.1, 6.4]
```

¿Por qué la segunda llamada trae el 45,10 de la primera? Python crea el valor por defecto **una sola vez**, cuando lee la línea del `def`, y lo guarda dentro de la función. Si ese valor es una lista, que se puede cambiar (un objeto **mutable**, *mutable*), todas las llamadas sin lista usan la misma, y cada una la deja con lo que le agregó. Puedes verla con `agregar.__defaults__`. La corrección es un patrón que verás en todo el código Python: el valor por defecto es `None`, que no se cambia, y la lista se crea dentro:

```
def agregar(monto, lista=None):
    if lista is None:
        lista = []
    lista.append(monto)
    return lista
```

Ahora cada llamada sin lista crea la suya y las dos respuestas son `[45.1]` y `[6.4]`. Con números, cadenas y `None` como valor por defecto no hay problema: no se pueden cambiar por dentro. La trampa existe con cualquier objeto que se pueda cambiar, como listas, diccionarios y conjuntos. El programa `cap01_por_que_python/05_trampa_valor_por_defecto.py` la muestra y la arregla. La documentación oficial la recoge entre sus [preguntas frecuentes](https://docs.python.org/es/3/faq/programming.html#why-are-default-values-shared-between-objects).

*Diagrama: **El valor por defecto se crea una vez.** A la izquierda, `def agregar(monto, lista=[])`: la lista nace al leer el `def`; `agregar(45.10)` la deja en `[45.1]` y `agregar(6.40)` usa la misma y la deja en `[45.1, 6.4]`, con lo de la llamada anterior. A la derecha, `def agregar_bien(monto, lista=None)`: en cada llamada, `if lista is None: lista = []` crea una lista nueva, y las respuestas son `[45.1]` y `[6.4]`.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/01-por-que-python.html#01-diagrama-6))

> **Laboratorio interactivo: La trampa del valor por defecto mutable: llama dos veces a la función y mira qué guarda la lista**
>
> Elige cómo se escribe el valor por defecto, `lista=[]` o `lista=None`, y pulsa los botones para llamar a la función. A la izquierda ves lo que la función guarda dentro; a la derecha, el registro de llamadas con lo que devolvió cada una. Prueba con `lista=[]`: llama dos veces seguidas y mira qué pasa con la lista guardada; después pasa una lista propia, y por último cambia a `lista=None` y repite. Abajo, el mismo programa en un editor, para que lo corras en Python de verdad.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/01-por-que-python.html#01-lab-2

### Práctica (en el navegador): Encuentra la lista escondida dentro de la función

Vas a usar el editor del laboratorio «La trampa del valor por defecto mutable», en esta misma página.

1. En el laboratorio elige `lista=[]` y pulsa «Empezar de nuevo». Ejecuta el programa del editor y mira las tres líneas que imprime.
2. Agrega al final la línea `print(agregar(3.20, []))` y ejecuta.
3. Cambia la definición a `def agregar(monto, lista=None):`, agrega dentro las dos líneas ` if lista is None:` y ` lista = []` antes de `lista.append(monto)`, y ejecuta otra vez.

**Qué observar:** en el paso 1 salen `[45.1]`, `[45.1, 6.4]` y `([45.1, 6.4],)`: la tupla de `__defaults__` guarda la lista que ya tiene los dos montos. En el paso 2 aparece una cuarta línea, `[3.2]`: la llamada con una lista propia no toca la guardada, y la tercera línea sigue igual. En el paso 3, la tercera línea cambia a `(None,)` y las dos primeras dan `[45.1]` y `[6.4]`: el valor por defecto ya no puede arrastrar nada.

## El estilo de Python: PEP 8 y «el Zen de Python»

Python tiene una manera de proponer cambios y de acordar costumbres: los **PEP** (*Python Enhancement Proposals*, propuestas de mejora de Python), documentos numerados que están en [peps.python.org](https://peps.python.org/). Dos se leen mucho. El **PEP 8** es la guía de estilo: cuatro espacios por nivel, líneas de hasta 79 caracteres, nombres de variables y funciones en minúsculas con guiones bajos (`total_del_mes`, no `totalDelMes`), nombres de clases con mayúscula inicial en cada palabra (`Gasto`) y constantes en mayúsculas (`CATEGORIAS`). No es una regla del lenguaje: Python corre el programa aunque no la sigas. Es un acuerdo, que hace que casi todo el código Python que encuentres se vea igual y se lea fácil.

Existen herramientas que la revisan o la aplican por ti, como [Ruff](https://docs.astral.sh/ruff/) o [Black](https://black.readthedocs.io/). Las usarás cuando el proyecto crezca; por ahora basta con escribir como en los ejemplos.

El **PEP 20**, «el Zen de Python», es una lista de diecinueve aforismos de Tim Peters sobre cómo se escribe bien en Python. Python los imprime si escribes `import this`. Algunos, traducidos:

- «Bello es mejor que feo.»
- «Explícito es mejor que implícito.»
- «Simple es mejor que complejo.»
- «La legibilidad cuenta.»
- «Debería haber una, y preferiblemente solo una, manera obvia de hacerlo.»

No son reglas que se apliquen a la letra: son criterios para decidir entre dos formas de escribir lo mismo. Cuando dudes entre una línea ingeniosa y dos líneas claras, el Zen dice cuál.

Si tienes Python instalado, puedes leer el poema completo desde cualquier terminal. La opción `-c` de Python significa «corre este texto como programa», y `import this` trae un módulo que, al importarse, imprime el título y los diecinueve aforismos, entre ellos las cinco frases de arriba, en inglés:

```
# Windows
py -c "import this"

# macOS y Linux
python3 -c "import this"
```

## El registro de gastos: el ejemplo que crece en todo el curso

El resto del curso recorre un solo ejemplo: **tu registro de gastos personales**. No hay personajes ni tiendas: los datos son inventados y la moneda, USD. Empezaste con una lista de cinco montos, los de diciembre de 2026, y una función `resumen`. El proyecto completo es el código de [gastos.zip](https://aaramirez.github.io/programacion-python/gastos.zip), con la carpeta de cada capítulo (`cap01_por_que_python/`, `cap02_valores_tipos_y_cadenas/`, y así) y, aparte, el programa terminado en la carpeta `registro/`. Cada capítulo agrega una pieza:

| Capítulo | El registro de gastos pasa a ser… |
|---|---|
| 1 | una lista de montos, una función `resumen` y la trampa del valor por defecto |
| 2 | líneas de texto partidas con `split`, montos con `Decimal` y reportes con f-strings |
| 3 | una lista de tuplas, ordenada por monto |
| 4 | una lista de diccionarios, con totales por categoría |
| 5 | generadores que leen y suman sin listas intermedias |
| 6 | la clase `Gasto` y su versión con `dataclass` |
| 7 | un paquete: `modelo.py`, `almacen.py` y `reportes.py` |
| 8 | un proyecto con su entorno virtual y su `requirements.txt` |
| 9 | archivos CSV (*comma-separated values*, valores separados por comas) y JSON (*JavaScript Object Notation*, texto estructurado) |
| 10 | excepciones propias: `MontoInvalido`, `CategoriaDesconocida`, `FechaInvalida` |
| 11 | el programa completo, con `python -m registro total`, y sus pruebas |

Con el proyecto terminado, `python -m registro total` imprime `12 gastos, total 275,99 USD`. Hoy tienes una lista de cinco montos, 87,40 USD en total. En cada capítulo, ese número se calculará de una forma más completa.

> **En la práctica.** **Un script en lugar de una hoja de cálculo repetida.** Mucho trabajo de oficina es repetir una tarea sobre datos: sumar columnas, buscar filas, armar un resumen cada mes. Python es el lenguaje habitual para sacar esa tarea de la hoja y dejarla escrita: un archivo corto que se corre cada vez, da el mismo resultado y se puede revisar. La biblioteca estándar trae lo básico (lo verás en el capítulo 7) y paquetes públicos como [pandas](https://pandas.pydata.org/) para tablas, [Django](https://www.djangoproject.com/) o [FastAPI](https://fastapi.tiangolo.com/) para servicios web y [PyTorch](https://pytorch.org/) para aprendizaje automático usan el mismo lenguaje que este curso. Lo que aprendes aquí sirve en todos.

## Lo que te llevas

**Escribir Python como se lee: corto, claro y con sangría que muestra la estructura.** Python nació en 1989 y se publicó en 1991 con una idea: que el código se lea. Corre en esta página con Pyodide, en tu computador con `py` o `python3` y en un cuaderno de Jupyter, y en los tres es el mismo lenguaje. Los bloques se abren con dos puntos y se marcan con cuatro espacios de sangría, no con llaves. `for` recorre los elementos de una colección, y un `if` acepta cualquier valor: lo vacío y el cero son falsos, y todo lo demás es verdadero. Una función recibe argumentos por posición o por nombre, con valores por defecto, `*args` y `**kwargs`; y un valor por defecto que se puede cambiar, como `[]`, se crea una sola vez, así que se reemplaza por `None`. El PEP 8 y el Zen de Python ponen el criterio: nombres con guiones bajos, líneas cortas y la legibilidad primero.

## Pruébate

### Pruébate

- **¿Qué marca dónde empieza y termina un bloque en Python?**
  Respuesta: Los dos puntos al final de la línea que lo abre y la sangría de las líneas que le siguen, de cuatro espacios por nivel. El bloque termina en la primera línea que vuelve a la sangría anterior.
- **¿Qué imprime `print("listo")` sin sangría después de un `for`: una vez por vuelta o una sola vez?**
  Respuesta: Una sola vez, cuando el `for` termina: sin sangría no pertenece al bloque del bucle. Con cuatro espacios, correría en cada vuelta.
- **Di cuáles de estos valores cuentan como falsos: `0`, `"0"`, `[]`, `[0]`, `None`, `0.0`.**
  Respuesta: Son falsos `0`, `[]`, `None` y `0.0`. `"0"` y `[0]` son verdaderos porque no están vacíos.
- **¿Por qué `if monto:` puede ser un error si un gasto puede valer 0?**
  Respuesta: Porque el 0 cuenta como falso y el programa trataría un gasto de cero igual que un monto que no se escribió. Para preguntar si falta el monto se usa `if monto is None:`.
- **`def f(a, b=2, *args, **kwargs)`: ¿qué llega a `args` y qué a `kwargs` en `f(1, 5, 6, 7, x=8)`?**
  Respuesta: `a` vale 1 y `b` vale 5; `args` es `(6, 7)`, la tupla de los de posición que sobran, y `kwargs` es `{"x": 8}`, el diccionario de los de nombre.
- **¿Por qué `def agregar(monto, lista=[])` guarda montos entre llamadas?**
  Respuesta: Porque Python crea el valor por defecto una sola vez, al leer el `def`, y todas las llamadas sin lista usan esa misma lista, que se puede cambiar. La corrección es `lista=None` y crear la lista dentro de la función.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué otros lenguajes influyeron en el diseño de Python además de ABC?
   Pista: busca «Python history Modula-3 C» en las propias palabras de Guido van Rossum sobre el origen de Python.
2. ¿Qué cambió en Python 3 que rompió la compatibilidad con Python 2?
   Pista: busca «What's New In Python 3.0» y mira el cambio de `print` y el de la división entre enteros.
3. ¿Qué es un byte code y dónde guarda CPython los archivos `.pyc`?
   Pista: busca «CPython bytecode» y la carpeta `__pycache__`.
4. ¿Cómo se compila un programa en C a WebAssembly para que corra en el navegador?
   Pista: busca «Emscripten» y «Pyodide how it works».
5. ¿Qué proponía el PEP 8 sobre el largo de línea y por qué son 79 caracteres?
   Pista: lee la sección «Maximum Line Length» de peps.python.org/pep-0008.
6. ¿Quién es Tim Peters y qué más hizo por Python, además del Zen?
   Pista: busca «Timsort» y «Tim Peters Python».

## Para saber más

### Para saber más

- [El tutorial de Python](https://docs.python.org/es/3/tutorial/index.html) · la guía oficial para quien ya programa, en español
- [PEP 8: guía de estilo](https://peps.python.org/pep-0008/) · las costumbres de estilo del código Python, en inglés
- [PEP 20: el Zen de Python](https://peps.python.org/pep-0020/) · los diecinueve aforismos, en inglés
- [Versiones de Python y su calendario](https://devguide.python.org/versions/) · qué versión recibe qué tipo de arreglos y hasta cuándo, en inglés
- [Python Tutor](https://pythontutor.com/) · el visualizador gratuito y sin registro que ejecuta un programa línea por línea y dibuja las variables, en inglés
