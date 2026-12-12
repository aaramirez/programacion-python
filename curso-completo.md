# Programación en Python

> El lenguaje Python para quien ya conoce las bases de la programación: tipos y cadenas, colecciones, iteradores y generadores, clases, módulos, entornos virtuales con pip, archivos y excepciones, con código que corre en la misma página.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/programacion-python/

---

# Tabla de contenido

*Los 11 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-python/temario.html.

## Parte 1 · Python desde lo que ya sabes

Las ideas de cualquier lenguaje escritas a la manera de Python, y los materiales con los que trabaja: números, texto y la idea de que todo es un objeto.

### 01. Por qué Python y cómo se escribe

De dónde viene Python, dónde corre y cómo se escriben en él las condiciones, los bucles y las funciones que ya conoces.

- Python (1991, Guido van Rossum): un lenguaje pensado para leerse
- Dónde corre Python: en esta página (Pyodide), en tu computador y en un cuaderno de Jupyter
- La sangría como sintaxis: bloques sin llaves
- `if`, `while` y `for` a la manera de Python: recorrer elementos, no índices (las condiciones y los bucles en general están en Fundamentos de programación)
- Valores que cuentan como falsos: `0`, `""`, `None` y las colecciones vacías
- `def`: argumentos por posición y por nombre, valores por defecto, `*args` y `**kwargs` (las funciones en general están en Fundamentos de programación)
- El estilo de Python: PEP 8 y «el Zen de Python»
- El registro de gastos: el ejemplo que crece en todo el curso

**Laboratorios**

- El mismo programa en pseudocódigo y en Python, lado a lado: cambia una línea y mira su pareja
- La trampa del valor por defecto mutable: llama dos veces a la función y mira qué guarda la lista

**Lo que te llevas:** Escribir Python como se lee: corto, claro y con sangría que muestra la estructura.

### 02. Valores, tipos y cadenas en Python

Números, booleanos y texto en Python: todo es un objeto, las variables son etiquetas y las cadenas no se modifican.

- Números: `int` sin límite de tamaño y `float`, división entera, resto y potencia
- Por qué `0.1 + 0.2` no da exactamente `0.3`, y `decimal` para el dinero
- Todo es un objeto: variables como etiquetas, `type()` e `id()`
- Convertir entre tipos: `int()`, `float()`, `str()` y `bool()`
- Cadenas: comillas simples, dobles y triples, índices y rebanadas
- Métodos útiles: `upper`, `strip`, `replace`, `split`, `join`
- f-strings: mezclar texto y valores con formato
- Las cadenas no se modifican: se crea una nueva

**Laboratorios**

- Visualizador de etiquetas: ejecuta línea por línea y mira a qué objeto apunta cada nombre
- Regla de índices: mueve los extremos de una rebanada y mira qué parte del texto queda
- Formateador: cambia el patrón de una f-string y ve el monto con decimales, separadores y moneda

**Lo que te llevas:** Separar los datos de su presentación: calcular con números y dar formato al final.

## Parte 2 · Colecciones e iteración

Las colecciones de Python y el protocolo que permite recorrerlas todas igual: listas, tuplas, diccionarios, conjuntos, iteradores y generadores.

### 03. Listas y tuplas

Guardar muchos valores en orden, recorrerlos, ordenarlos y transformarlos con comprensiones.

- Listas: crear, leer por índice, agregar y quitar (las colecciones en general están en Fundamentos de programación)
- Recorrer con `for`, `enumerate` y `zip`
- Ordenar con `sorted` y `sort`, con `key` y `lambda`; `len`, `sum`, `min`, `max`
- Comprensiones de listas: transformar y filtrar en una línea
- Tuplas: valores que van juntos y no cambian; desempaquetar
- Dos nombres para la misma lista: copiar frente a compartir

**Laboratorios**

- Una lista como fila de cajas: agrega, quita y ordena y mira cómo se mueven los índices
- De bucle a comprensión: el mismo filtro de gastos escrito de las dos formas, con el resultado lado a lado
- Dos variables, una lista: cambia una y mira qué le pasa a la otra

**Lo que te llevas:** Una colección y una operación que se aplica a cada elemento.

### 04. Diccionarios y conjuntos

Buscar por nombre en lugar de por posición, contar por categoría y quitar repetidos.

- Diccionarios: claves y valores
- Leer, agregar y actualizar; `get` para claves que pueden no estar
- Recorrer claves, valores y pares con `items`
- Contar y agrupar: el total de gastos por categoría, con `defaultdict` y `Counter`
- Conjuntos: valores sin repetir, unión e intersección
- Estructuras anidadas: una lista de diccionarios
- Elegir la colección: lista, tupla, diccionario o conjunto

**Laboratorios**

- Agrupador: escribe gastos con su categoría y mira cómo se arma el diccionario de totales
- Buscar en una lista frente a buscar en un diccionario: cuántos pasos da cada uno con 10, 1 000 y 100 000 elementos

**Lo que te llevas:** Buscar por clave en lugar de recorrer todo.

### 05. Iteradores y generadores

Qué hace `for` por dentro, y funciones con `yield` que producen valores de a uno sin cargar todo en memoria.

- Iterable e iterador: `iter`, `next` y `StopIteration`
- Qué hace `for` por dentro
- Generadores con `yield`: una función que se pausa y continúa
- Expresiones generadoras: la comprensión perezosa (*lazy*)
- Cadenas de generadores: leer, filtrar y sumar sin listas intermedias
- `itertools`: `islice`, `chain`, `groupby` y compañía
- Cuándo conviene un generador y cuándo una lista

**Laboratorios**

- Generador en cámara lenta: pide el siguiente valor y mira dónde se pausa la función y qué recuerda
- Memoria con lista frente a generador: procesa un millón de gastos simulados y compara la memoria usada

**Lo que te llevas:** Producir los datos a medida que se necesitan, no todos de una vez.

## Parte 3 · Organizar el código

Cuando el programa crece se divide: tipos propios para los datos, módulos que agrupan lo relacionado y un entorno aislado para las dependencias de cada proyecto.

### 06. Tus propios tipos: clases y objetos

Juntar datos y comportamiento en un objeto: clases, `__init__`, métodos y `dataclass`.

- Por qué un tipo propio: el gasto como algo más que un diccionario
- `class`, `__init__` y `self`
- Atributos y métodos
- `__str__` y `__repr__`: cómo se muestra un objeto
- Métodos especiales: que tus objetos se comparen, se sumen y se recorran
- `@dataclass`: clases de datos sin escribir de más
- Lo justo de herencia (la orientación a objetos como paradigma está en Ingeniería de software)

**Laboratorios**

- Fábrica de objetos: crea varios gastos a partir de la misma clase y mira el estado de cada uno
- Diccionario frente a `dataclass`: el mismo error de nombre de campo, y quién lo atrapa primero

**Lo que te llevas:** Modelar los datos del problema con tipos que tengan nombre.

### 07. Módulos, paquetes y la biblioteca estándar

Repartir el programa en archivos y usar lo que Python ya trae.

- Un módulo es un archivo: `import` y `from ... import`
- `if __name__ == "__main__"`
- Paquetes: carpetas con módulos y `__init__.py`
- Dónde busca Python los módulos: `sys.path`
- La biblioteca estándar: `math`, `random`, `datetime`, `statistics`, `pathlib`
- Importaciones circulares y cómo evitarlas

**Laboratorios**

- Dónde busca Python: escribe un `import` y sigue la búsqueda por las carpetas hasta encontrar el módulo
- Divide el registro de gastos en tres archivos y mira el mapa de quién importa a quién

**Lo que te llevas:** Cada archivo con una responsabilidad.

### 08. Entornos virtuales y paquetes con pip

Instalar Python en tu computador, traer paquetes de PyPI y aislar las dependencias de cada proyecto.

- Instalar Python en tu computador, con los comandos de cada sistema operativo
- Paquetes de terceros: PyPI y `pip install`
- El problema: dos proyectos que piden versiones distintas del mismo paquete
- Entornos virtuales con `venv`: crear, activar y desactivar
- `requirements.txt` y versiones fijas para que el proyecto se instale igual en otra máquina
- `pyproject.toml` y herramientas más nuevas como uv
- La terminal a fondo está en Línea de comandos y PowerShell

**Laboratorios**

- Dos proyectos, dos entornos: instala versiones distintas de un paquete en cada uno y mira qué ve cada programa
- Árbol de dependencias: agrega un paquete y mira qué otros paquetes arrastra

**Lo que te llevas:** Las dependencias de cada proyecto, aisladas y escritas.

## Parte 4 · Programas que duran

Un programa útil guarda sus datos y maneja sus errores a la manera de Python. Cierra con el registro de gastos completo.

### 09. Leer y guardar archivos

Texto, CSV y JSON: que los datos sobrevivan al cerrar el programa.

- Rutas: absolutas, relativas y `pathlib`
- Abrir, leer y escribir con `open` y `with`
- Codificación: por qué UTF-8 y qué pasa con las tildes
- CSV con el módulo `csv`
- JSON con el módulo `json`
- Leer archivos grandes línea por línea, con un generador

**Laboratorios**

- Modos de apertura: `r`, `w`, `a`, `x` y `r+`, y lo que le pasa al archivo con cada uno
- Un sistema de archivos en la página: guarda gastos en CSV y en JSON, ábrelos y compara cómo se ven

**Lo que te llevas:** Guardar en formatos de texto abiertos que otro programa pueda leer.

### 10. Excepciones en Python

Cómo maneja Python lo que puede fallar: el *traceback*, `try` y sus bloques, la jerarquía de excepciones y las propias.

- Un error es una excepción: lo común está en Fundamentos y lo propio de Python, aquí
- El *traceback* de Python y los nombres de sus excepciones más comunes
- `try`, `except`, `else` y `finally`
- La jerarquía de excepciones: atrapar el error preciso, no todos
- `raise` y excepciones propias
- `with` y los administradores de contexto: limpiar aunque algo falle
- Otras formas de manejar errores: el patrón Result está en Ingeniería de software

**Laboratorios**

- Árbol de excepciones: elige un `except` y mira qué errores atrapa y cuáles se le escapan
- Entrada a prueba de errores: escribe montos inválidos y mira qué bloque atrapa cada uno

**Lo que te llevas:** Fallar con un mensaje claro en el lugar donde se detecta el problema.

### 11. Proyecto final: el registro de gastos completo

Todo junto: un programa de línea de comandos con módulos, entorno virtual, archivos, excepciones y pruebas.

- El enunciado: qué debe hacer el programa
- La estructura de carpetas, los módulos y el entorno virtual
- Leer los gastos del archivo y guardarlos cuando cambian
- Reportes: total por categoría y por mes, con generadores
- Las excepciones que hay que manejar
- Las pruebas con pytest que lo cuidan (la primera prueba está en Fundamentos de programación)
- Ejecutarlo desde la terminal, en cada sistema operativo
- Pedirle a un asistente que mejore el proyecto: tipos, validación de la entrada, manejo de errores y pruebas, y cómo revisar lo que propone

**Laboratorios**

- El registro de gastos en la página: agrega gastos, genera reportes y corre sus pruebas
- Un cambio de requisito: agrega la categoría «sin clasificar» y mira qué pruebas avisan

**Lo que te llevas:** Dividir, guardar, proteger y probar: el esqueleto de cualquier programa en Python.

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

---

# Tus propios tipos: clases y objetos

*En el capítulo anterior cada gasto era un diccionario: cómodo, pero sin reglas. Si escribes mnto en lugar de monto, Python no se queja; el error aparece más adelante, lejos de su causa, o no aparece y el total sale mal. Este capítulo te enseña a crear tu propio tipo, Gasto, que junta los datos de un gasto con lo que sabe hacer. Aprendes class, __init__ y self, cómo se muestra un objeto, los métodos especiales que dejan comparar y recorrer tus objetos y el atajo @dataclass, con el que queda el Gasto definitivo del proyecto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-python/06-clases-y-objetos.html.

Hasta aquí tu registro de gastos guardó cada gasto en un diccionario con cuatro claves: `fecha`, `descripcion`, `categoria` y `monto`. Funciona, y para empezar es lo correcto. Pero un diccionario no sabe qué es un gasto: acepta cualquier clave, no avisa si falta una y no trae nada de lo que un gasto sabe hacer, como decir de qué mes es. Este capítulo resuelve eso con una herramienta de casi todos los lenguajes y que en Python se escribe corta: la **clase** (*class*). Al final tendrás el tipo `Gasto` tal como está en el proyecto `gastos`, con sus montos como `Decimal`, como se explicó en el [capítulo 2](https://aaramirez.github.io/programacion-python/02-valores-tipos-y-cadenas.html).

La orientación a objetos como forma de pensar un programa, con sus principios y sus patrones de diseño, se estudia en [Ingeniería de software](https://aaramirez.github.io/desarrollo-de-aplicaciones/05-patrones-gof.html). Aquí se ve solo lo que Python te da para escribir tus tipos.

## Por qué un tipo propio: el gasto como algo más que un diccionario

Ya usas clases sin saberlo: `date`, `Decimal`, `list` y `str` son clases de Python. Un **tipo** (*type*) es un molde que dice qué datos tiene algo y qué se puede hacer con él. Una **clase** es la forma de escribir ese molde, y un **objeto** (*object*) o **instancia** (*instance*) es una pieza hecha con ese molde.

> **Imagínalo así.** Un formulario impreso en blanco y los formularios llenos. El formulario en blanco, con sus cuatro casillas («fecha», «descripción», «categoría», «monto»), es la clase: dice qué datos tiene un gasto. Cada formulario lleno es un objeto: el del café, el del taxi, el del mercado. Todos tienen las mismas casillas, pero cada uno con sus propios datos. Y si alguien intenta escribir en una casilla que no existe, el formulario se lo impide.

*Diagrama: **La clase es el molde; cada objeto, una pieza con sus propios datos.** A la izquierda, la clase `Gasto`: los cuatro campos que todo gasto tiene (`fecha`, `descripcion`, `categoria`, `monto`) y los dos métodos que sabe hacer (`es_del_mes`, `con_propina`). Al centro, dos objetos hechos con ese molde: `cafe` (2026-12-07, Café, comida, 3.20) y `taxi` (2026-12-02, Taxi, transporte, 6.40). A la derecha, una nota: los datos son de cada objeto, y los métodos son del molde.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/06-clases-y-objetos.html#06-diagrama-1))

El diccionario tiene un problema que se nota recién cuando te equivocas. El programa `01_gasto_como_diccionario.py` guarda el café de hoy y escribe mal una clave al actualizar el monto:

```
gasto = {"fecha": "2026-12-07", "descripcion": "Café", "categoria": "comida", "monto": 3.20}
gasto["mnto"] = 4.00      # un error de nombre: no avisa, crea un campo nuevo
print(gasto)
print(gasto["monto"])
```

```
{'fecha': '2026-12-07', 'descripcion': 'Café', 'categoria': 'comida', 'monto': 3.2, 'mnto': 4.0}
3.2
```

Python aceptó la clave `mnto` y creó un campo más. El monto real no cambió, y no hubo ningún aviso. Si en lugar de escribir se lee, el error sí aparece, pero no donde estaba el descuido: `02_error_en_diccionario.py` termina con un `KeyError`, y en un programa real esa lectura podría estar a cientos de líneas de donde se armó el diccionario.

```
Traceback (most recent call last):
  File "…\cap06_clases_y_objetos\02_error_en_diccionario.py", line 4, in <module>
    print("Total con propina:", gasto["mnto"] * 1.1)
                                ~~~~~^^^^^^^^
KeyError: 'mnto'
```

(La ruta va acortada con `…`; las marcas `~` y `^` pueden verse distintas según la versión de Python.) Una clase corrige eso: sus campos tienen nombre y lugar fijos, el error de nombre se detecta al instante, y el tipo puede llevar consigo lo que un gasto sabe hacer. Lo ves completo en la sección del `dataclass`.

## `class`, `__init__` y `self`

Una clase se define con la palabra `class`, un nombre que por costumbre empieza con mayúscula (`Gasto`) y un bloque con sangría. Su primera pieza es un método especial, `__init__` (de *initialize*, inicializar), que Python llama cada vez que se crea un objeto nuevo y que se encarga de poner sus datos. Este es el `Gasto` más simple posible, del programa `03_clase_gasto.py`:

```
from datetime import date
from decimal import Decimal

class Gasto:
    def __init__(self, fecha, descripcion, categoria, monto):
        self.fecha = fecha
        self.descripcion = descripcion
        self.categoria = categoria
        self.monto = monto

cafe = Gasto(date(2026, 12, 7), "Café", "comida", Decimal("3.20"))
taxi = Gasto(date(2026, 12, 2), "Taxi", "transporte", Decimal("6.40"))
```

`Gasto(…)` crea un objeto de la clase y lo devuelve; los nombres `cafe` y `taxi` quedan pegados a esos objetos, como etiquetas (el [capítulo 2](https://aaramirez.github.io/programacion-python/02-valores-tipos-y-cadenas.html) lo explica). Dentro de `__init__` aparece una palabra nueva, **`self`** (en español, «sí mismo»): es el objeto que se está creando. Lo que se escribe en `self.monto` queda guardado en ese objeto, y solo en él.

*Diagrama: **Qué pasa cuando escribes `cafe = Gasto(…)`.** Cinco cajas en fila. Uno: Python crea un objeto vacío de la clase `Gasto`. Dos: llama a `__init__` con `self` igual a ese objeto y los cuatro valores. Tres: `__init__` escribe `self.fecha = fecha`, `self.monto = monto` y así con los demás. Cuatro: devuelve el objeto, ya con sus cuatro atributos. Cinco: el nombre `cafe` queda pegado al objeto, como una etiqueta. Abajo, la nota de `self` como primer parámetro de todo método y la equivalencia `cafe.es_del_mes("2026-12")` igual a `Gasto.es_del_mes(cafe, "2026-12")`.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/06-clases-y-objetos.html#06-diagrama-2))

`self` no es una palabra reservada de Python: es un nombre, y la costumbre de todo el mundo es llamarlo así. Es el **primer parámetro** de todo método. Tú no lo pasas al llamar: Python lo pone solo, con el objeto que está a la izquierda del punto. Por eso `cafe.es_del_mes("2026-12")` es lo mismo que `Gasto.es_del_mes(cafe, "2026-12")`, y por eso en la definición hay un parámetro más que en la llamada.

En otros lenguajes se ve distinto. JavaScript escribe `constructor(fecha, …)` y usa `this`, que es implícito: no aparece en la lista de parámetros. Python lo hace explícito, y es una de las decisiones de diseño del lenguaje: «lo explícito es mejor que lo implícito», una de las frases del Zen de Python del [capítulo 1](https://aaramirez.github.io/programacion-python/01-por-que-python.html).

## Atributos y métodos

Lo que un objeto guarda se llama **atributo** (*attribute*): `cafe.monto`, `cafe.descripcion`. Lo que un objeto sabe hacer se llama **método** (*method*): una función definida dentro de la clase, cuyo primer parámetro es `self`. Con la clase de antes, dos métodos:

```
class Gasto:
    def __init__(self, fecha, descripcion, categoria, monto):
        ...   # igual que antes

    def es_del_mes(self, mes):
        return f"{self.fecha:%Y-%m}" == mes

    def con_propina(self, porcentaje):
        return self.monto + self.monto * Decimal(porcentaje) / 100
```

`es_del_mes` compara el mes de la fecha del gasto (con el formato `%Y-%m` de las fechas, que da `2026-12`) con el texto que le pasas. `con_propina` calcula cuánto sería el gasto con un porcentaje más; con `Decimal`, el resultado es exacto. El programa los usa y también muestra que cada objeto tiene su propio estado:

```
print(cafe.es_del_mes("2026-12"), cafe.es_del_mes("2026-11"))
print(taxi.con_propina(10))
cafe.monto = Decimal("3.50")
print(cafe.monto, taxi.monto)
print(type(cafe).__name__, isinstance(cafe, Gasto), cafe is taxi)
```

```
True False
7.04
3.50 6.40
Gasto True False
```

Cambiar `cafe.monto` no toca `taxi.monto`: son dos objetos, cada uno con sus datos. `type(cafe)` dice a qué clase pertenece, `isinstance(cafe, Gasto)` pregunta si es un `Gasto`, y `cafe is taxi` pregunta si son el mismo objeto, no si valen lo mismo. Una pregunta distinta, que se contesta más abajo.

Los atributos se pueden **añadir o cambiar desde fuera**, como hizo el programa con `cafe.monto = …`. Es cómodo y también riesgoso: si escribes `cafe.mnto = …`, Python crea un atributo nuevo sin avisar, igual que con el diccionario. Más adelante, `dataclass(frozen=True)` lo cierra.

> **Laboratorio interactivo: Fábrica de objetos: crea varios gastos a partir de la misma clase y mira el estado de cada uno**
>
> Escribe un gasto (descripción, categoría, monto y fecha) y pulsa «Crear gasto». El laboratorio arma un programa con la clase `Gasto` y un objeto por cada gasto, lo ejecuta con Python de verdad y dibuja una tarjeta por objeto con sus atributos y el resultado de `es_del_mes("2026-12")`. Con «Cambiar monto» modificas un solo objeto y ves que los demás no se enteran. El programa completo aparece abajo, para que veas qué línea produjo cada tarjeta.
>
> Cada acción arma el programa completo y lo ejecuta en Python.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/06-clases-y-objetos.html#06-lab-1

### Práctica (en el navegador): Crea objetos y comprueba que cada uno guarda lo suyo

Vas a usar el laboratorio «Fábrica de objetos», en esta misma página.

1. Pulsa «Crear gasto» con los datos que trae (Pan, comida, 2,50, 2026-12-08). Aparecen las tarjetas de `g1`, `g2` y `g3`.
2. Crea otro con la fecha `2026-11-20`. Mira la última línea de su tarjeta.
3. En «Cambiar el monto de», elige `g1`, escribe `9,99` y pulsa «Cambiar monto». Mira las demás tarjetas.
4. Lee el programa de abajo y busca la línea que hizo el cambio.

**Qué observar:** en el paso 2, la tarjeta nueva dice `es_del_mes("2026-12") False`: el método usa los datos de ese objeto, no los de otro. En el paso 3, solo la tarjeta de `g1` cambia su monto (el campo se resalta) y `g2` y `g3` siguen igual: la clase es una sola, pero cada objeto guarda su estado. En el paso 4, la línea es `g1.monto = Decimal("9.99")`, agregada al final del programa.

## `__str__` y `__repr__`: cómo se muestra un objeto

Si imprimes un objeto de una clase recién escrita, Python no sabe cómo mostrarlo y muestra algo como `<__main__.Gasto object at 0x000001DD2AEE9AC0>`. No dice nada de lo que el gasto tiene. Para mejorarlo hay dos métodos especiales, y conviene entender para qué sirve cada uno:

- **`__str__`** (de *string*) da el texto **para quien lee**: el que se ve con `print(objeto)` y dentro de una f-string. Debe ser claro y corto.
- **`__repr__`** (de *representation*) da el texto **para quien programa**: el que se ve al escribir el objeto en la consola, dentro de una lista y al depurar. Idealmente muestra cómo se escribiría el código para crear el mismo objeto.

```
class Gasto:
    ...   # __init__ como antes

    def __str__(self):
        return f"{self.fecha.isoformat()}  {self.descripcion} ({self.categoria}): {self.monto} USD"

    def __repr__(self):
        return f"Gasto({self.fecha!r}, {self.descripcion!r}, {self.categoria!r}, {self.monto!r})"
```

El `!r` dentro de una f-string pide el `repr` del valor en lugar de su texto normal: así las cadenas salen con comillas y los `Decimal` como `Decimal('3.20')`. El programa `04_str_y_repr.py` los muestra lado a lado:

```
2026-12-07  Café (comida): 3.20 USD
Gasto(datetime.date(2026, 12, 7), 'Café', 'comida', Decimal('3.20'))
[Gasto(datetime.date(2026, 12, 7), 'Café', 'comida', Decimal('3.20'))]
2026-12-07  Café (comida): 3.20 USD
```

La primera línea es `print(cafe)`, la segunda `print(repr(cafe))`, la tercera `print([cafe])`: una lista muestra el `repr` de sus elementos, no su `str`. La cuarta es una f-string. Si defines solo uno de los dos, define `__repr__`: cuando falta `__str__`, Python usa `__repr__` en su lugar, pero no al revés.

## Métodos especiales: que tus objetos se comparen, se sumen y se recorran

`__init__`, `__str__` y `__repr__` son **métodos especiales** (*special methods* o *dunder methods*, de *double underscore*, doble guion bajo, porque empiezan y terminan con `__`). Python los llama por ti cuando usas ciertas operaciones. No los llamas tú: escribes `a < b` y Python busca `a.__lt__(b)`. Esta es la tabla de los que usarás con el registro:

*Diagrama: **Lo que escribes y el método especial que Python llama.** Siete filas. `print(g)` y las f-strings llaman a `__str__`. `g` en la consola, dentro de una lista o con `repr(g)` llaman a `__repr__`. `a == b` llama a `__eq__`. `a < b`, `sorted(…)` y `max(…)` llaman a `__lt__`. `len(registro)` llama a `__len__`. Un `for` sobre `registro` llama a `__iter__`. `registro_1 + registro_2` llama a `__add__`. Una nota recuerda que Python los llama; tú no.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/06-clases-y-objetos.html#06-diagrama-3))

El programa `05_metodos_especiales.py` define dos de ellos en `Gasto` y tres en una clase nueva, `Registro`, que guarda una lista de gastos:

```
class Gasto:
    ...
    def __eq__(self, otro):
        if not isinstance(otro, Gasto):
            return NotImplemented
        return (self.fecha, self.descripcion, self.categoria, self.monto) == (
            otro.fecha, otro.descripcion, otro.categoria, otro.monto)

    def __lt__(self, otro):
        return self.monto < otro.monto

class Registro:
    def __init__(self, gastos=()):
        self._gastos = list(gastos)

    def __len__(self):
        return len(self._gastos)

    def __iter__(self):
        return iter(self._gastos)

    def __add__(self, otro):
        return Registro(self._gastos + otro._gastos)
```

`__eq__` decide cuándo dos gastos son «el mismo»: aquí, cuando tienen los cuatro datos iguales. Sin él, `==` compara si son literalmente el mismo objeto. `__lt__` («menor que») le da a Python un criterio de orden, y con solo ese método funcionan `<`, `sorted` y `max`. `Registro` guarda su lista en un atributo con guion bajo al principio, `_gastos`, la costumbre de Python para decir «esto es interno, no lo toques desde fuera». Con `__len__` responde a `len()`; con `__iter__`, a un `for`, y ahí se une con el capítulo anterior: `__iter__` es el método que devuelve el iterador. Con `__add__` se pueden sumar dos registros con `+`. El programa lo prueba:

```
print(cafe == otro_cafe, cafe is otro_cafe)
print(cafe < taxi, taxi < cafe)
print(sorted([taxi, cafe]))
print(max([cafe, taxi]))
todo = noviembre + diciembre
print(len(todo))
for g in todo:
    print(g)
print(sum(g.monto for g in todo))
```

```
True False
True False
[Gasto(2026-12-07, 'Café', 3.20), Gasto(2026-12-02, 'Taxi', 6.40)]
Gasto(2026-12-02, 'Taxi', 6.40)
3
Gasto(2026-11-03, 'Mercado', 42.30)
Gasto(2026-12-02, 'Taxi', 6.40)
Gasto(2026-12-07, 'Café', 3.20)
51.90
```

Mira la primera línea: `cafe == otro_cafe` es `True` (tienen los mismos datos) y `cafe is otro_cafe` es `False` (son dos objetos distintos en memoria). Esa es la diferencia entre **igualdad** e **identidad**. Hay un detalle que conviene saber: cuando defines `__eq__` a mano, Python deja de generar `__hash__`, el método que permite usar un objeto en un conjunto o como clave de un diccionario, y tu clase deja de poder usarse así. Para casos como este hay un atajo que escribe todo eso bien, y es el tema de la sección siguiente.

### Práctica (en la terminal): Quita un método especial y mira el error

Con el proyecto `gastos` abierto en una terminal, corre el programa tal como está y después rómpelo.

```
# Windows
py cap06_clases_y_objetos/05_metodos_especiales.py

# macOS y Linux
python3 cap06_clases_y_objetos/05_metodos_especiales.py
```

1. Abre `05_metodos_especiales.py` en tu editor y borra los dos renglones del método `__lt__` de `Gasto` (el `def` y su `return`). Guarda.
2. Corre el programa otra vez con el mismo comando.
3. Vuelve a poner `__lt__` y, en su lugar, borra el método `__len__` de `Registro`. Corre otra vez.

**Qué observar:** en el paso 1 se imprime `True False` y después, en la línea de `print(cafe < taxi, taxi < cafe)`, termina con `TypeError: '<' not supported between instances of 'Gasto' and 'Gasto'`: sin `__lt__`, Python no sabe ordenar tus objetos. En el paso 3, el error cambia a `TypeError: object of type 'Registro' has no len()`. En los dos casos, el mensaje nombra la operación que falta; ese nombre te dice qué método especial hay que escribir.

## `@dataclass`: clases de datos sin escribir de más

Mira lo que tuviste que escribir para `Gasto`: un `__init__` que repite cada campo tres veces (en los parámetros, en el cuerpo y en cada `self.campo = campo`), un `__repr__` y un `__eq__`. Es el mismo código cada vez que alguien define una clase para guardar datos. Python 3.7 agregó un atajo en la biblioteca estándar: el **decorador** (*decorator*) **`@dataclass`** (*data class*, «clase de datos»), que escribe por ti esos métodos a partir de la lista de campos. Se agregó con la [**PEP** 557](https://peps.python.org/pep-0557/) (*Python Enhancement Proposal*, propuesta de mejora de Python: el documento donde se discute cada cambio del lenguaje), y es el `Gasto` que usa el proyecto final:

```
from dataclasses import dataclass
from datetime import date
from decimal import Decimal

@dataclass(frozen=True)
class Gasto:
    fecha: date
    descripcion: str
    categoria: str
    monto: Decimal

    @property
    def mes(self) -> str:
        return f"{self.fecha:%Y-%m}"
```

Cada campo se declara con su nombre y su **anotación de tipo** (*type hint*), como `fecha: date`. La anotación documenta qué se espera; Python no la hace cumplir al correr, pero las herramientas y los editores sí la usan. El decorador `@dataclass(frozen=True)` genera el `__init__`, el `__repr__` y el `__eq__`, y con `frozen=True` («congelado») hace al objeto **inmutable** (*immutable*): no se pueden cambiar sus campos después de crearlo, y como consecuencia también genera `__hash__`. La **propiedad** (*property*) `mes`, marcada con `@property`, se lee como un atributo (`cafe.mes`) pero se calcula cada vez a partir de los campos.

*Diagrama: **Lo que escribes con `@dataclass` y lo que Python genera.** A la izquierda, el código: el decorador `@dataclass(frozen=True)`, la clase `Gasto` con sus cuatro campos tipados y la propiedad `mes`. A la derecha, la lista de lo que Python genera por ti: `__init__` (recibe los cuatro valores y los guarda), `__repr__` (muestra los campos con su nombre), `__eq__` (dos gastos con los mismos datos son iguales), `__hash__` (por `frozen`, sirve en conjuntos y como clave) y `__setattr__` (con `frozen=True`, cambiar un campo falla). Abajo, lo que sigues escribiendo tú: lo propio del gasto.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/06-clases-y-objetos.html#06-diagrama-4))

El programa `06_dataclass.py` los prueba, y los resultados son estos:

```
Gasto(fecha=datetime.date(2026, 12, 7), descripcion='Café', categoria='comida', monto=Decimal('3.20'))
2026-12
True
4.50 3.20
1
```

El primero es el `repr` automático, con los campos nombrados. Después, `cafe.mes` da `2026-12`, y la comparación con un gasto de los mismos datos da `True` sin haber escrito `__eq__`. La cuarta línea usa `replace(cafe, monto=Decimal("4.50"))`, una función de `dataclasses` que **crea un gasto nuevo** con un campo cambiado y deja el original igual (`3.20`): cuando los objetos son inmutables, «cambiar» significa crear otro. La última línea mete dos gastos iguales en un conjunto y queda uno solo, porque `frozen=True` permite el `hash`.

Lo que se gana con un objeto congelado es seguridad. `07_frozen.py` intenta cambiar el monto y termina con un error que dice qué pasó:

```
Traceback (most recent call last):
  File "…\cap06_clases_y_objetos\07_frozen.py", line 16, in <module>
    cafe.monto = Decimal("99")
    ^^^^^^^^^^
  File "<string>", line 4, in __setattr__
dataclasses.FrozenInstanceError: cannot assign to field 'monto'
```

(La línea `<string>` es el método que `dataclass` generó por ti.) Y el error de nombre que se coló en el diccionario, aquí se detiene al crear el objeto. `08_error_de_campo.py` escribe `mnto=…` y falla en la misma línea:

```
TypeError: Gasto.__init__() got an unexpected keyword argument 'mnto'
```

El mensaje dice el nombre equivocado. Sin dataclass, no se enteraría nadie.

El `Gasto` del proyecto agrega dos cosas más, que aparecen cuando son necesarias. Una es un método `__post_init__`, que se ejecuta justo después de crear el objeto y comprueba que el monto sea positivo y la categoría exista: lanzaría una excepción propia si no, un tema del [capítulo 10](https://aaramirez.github.io/programacion-python/10-excepciones.html). La otra es un **método de clase** (*class method*), `desde_texto`, que arma un gasto a partir de los cuatro textos que llegan de un archivo. El proyecto final reúne todo en el [capítulo 11](https://aaramirez.github.io/programacion-python/11-proyecto-final.html).

*Diagrama: **El mismo error de nombre, atrapado en momentos distintos.** Una línea de tiempo del programa con cuatro puntos: crear el gasto, otras funciones, usar el campo mal escrito y el fin. Con un diccionario, el descuido al crear no da error, el programa sigue con datos mal armados y el `KeyError` aparece al usar el campo, lejos de la causa, y a veces nunca. Con un dataclass, el `TypeError` aparece al crear el gasto, en la línea del descuido, con el nombre del campo equivocado.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/06-clases-y-objetos.html#06-diagrama-6))

> **Laboratorio interactivo: Diccionario frente a `dataclass`: el mismo error de nombre de campo, y quién lo atrapa primero**
>
> Dos programas hacen lo mismo con los gastos del 1 y el 2 de diciembre: uno guarda cada gasto en un diccionario y el otro en un `dataclass`. Elige dónde está el descuido (al crear un gasto, al corregir un monto después, o en ninguna parte) y pulsa «Ejecutar los dos». Python de verdad corre cada programa; las líneas del error se marcan, y la lectura dice en cuál quedó el aviso, después de cuántas líneas ejecutadas, o si el programa terminó sin error y con el total equivocado.
>
> Amarillo: la línea con el descuido. Rojo: la línea donde Python se detuvo.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/06-clases-y-objetos.html#06-lab-2

### Práctica (en la terminal): Compara los dos errores con el mismo descuido

Con el proyecto `gastos` abierto en una terminal, corre los dos programas que fallan a propósito.

```
# Windows
py cap06_clases_y_objetos/02_error_en_diccionario.py
py cap06_clases_y_objetos/08_error_de_campo.py
py cap06_clases_y_objetos/07_frozen.py

# macOS y Linux
python3 cap06_clases_y_objetos/02_error_en_diccionario.py
python3 cap06_clases_y_objetos/08_error_de_campo.py
python3 cap06_clases_y_objetos/07_frozen.py
```

1. En cada salida, lee la última línea y anota el tipo de error y el nombre que menciona.
2. Anota, para cada uno, el número de línea de la última línea `File` que es de tu archivo y busca esa línea en el programa.
3. En `08_error_de_campo.py`, cambia `mnto=` por `monto=`, guarda y corre otra vez.

**Qué observar:** `02_` termina con `KeyError: 'mnto'`, que solo dice que la clave no existe; `08_`, con `TypeError: Gasto.__init__() got an unexpected keyword argument 'mnto'`, que dice qué constructor se llamó mal y con qué nombre; y `07_`, con `FrozenInstanceError: cannot assign to field 'monto'`, que dice qué campo no se puede cambiar. En el paso 3, el programa corre sin error y no imprime nada: crear un gasto bien escrito es silencioso.

## Lo justo de herencia

Una clase puede **heredar** (*inherit*) de otra: parte de todo lo que la primera tiene y le agrega o le cambia algo. Se escribe poniendo la clase base entre paréntesis. En el registro, un gasto fijo, como el internet de cada mes, es un gasto con un dato más, la periodicidad. El programa `09_herencia.py` lo escribe sobre el mismo `dataclass`:

```
@dataclass(frozen=True)
class Gasto:
    fecha: date
    descripcion: str
    categoria: str
    monto: Decimal

    def resumen(self) -> str:
        return f"{self.descripcion}: {self.monto} USD"

@dataclass(frozen=True)
class GastoFijo(Gasto):
    cada: str = "mes"

    def resumen(self) -> str:
        return super().resumen() + f" (cada {self.cada})"
```

`GastoFijo(Gasto)` tiene los cuatro campos de `Gasto` y uno más, `cada`, con un valor por defecto (los campos con valor por defecto van al final). Su método `resumen` **sustituye** al de `Gasto`, pero lo reutiliza con `super()`, que es «la clase de la que heredo»: llama al `resumen` original y le agrega algo.

```
Café: 3.20 USD
Internet: 29.99 USD (cada mes)
True False
Gasto
```

Las dos últimas líneas muestran la regla de la herencia: `isinstance(internet, Gasto)` es `True`, porque un `GastoFijo` **es un** `Gasto`, y `isinstance(cafe, GastoFijo)` es `False`, porque al revés no. Cualquier código que sepa trabajar con gastos sabe trabajar con gastos fijos, y es esa la razón de ser de la herencia.

*Diagrama: **Herencia: una clase que parte de otra.** A la izquierda, `Gasto` (con `fecha`, `descripcion`, `categoria`, `monto` y `resumen()`) y debajo `GastoFijo(Gasto)`, que tiene todo eso más el campo `cada` y un `resumen()` ampliado con `super()`; una flecha «es un» va de `GastoFijo` a `Gasto`. A la derecha, el mismo árbol en las excepciones del registro: `ErrorDeGasto` con tres hijas, `MontoInvalido`, `CategoriaDesconocida` y `FechaInvalida`, que se ven en el capítulo 10.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/06-clases-y-objetos.html#06-diagrama-5))

Aquí se llega al límite de lo que este curso cuenta de herencia, a propósito. En Python se usa menos de lo que se espera de otros lenguajes. Su uso más frecuente, y el que verás en el capítulo 10, es ordenar los errores en familias: `ErrorDeGasto` es la clase madre y sus hijas son los errores concretos, de modo que quien atrapa la madre atrapa todas. Para casi todo lo demás, una `dataclass` simple y funciones que la reciben bastan. Si más adelante necesitas herencia múltiple, clases abstractas o patrones de diseño, el lugar es [Ingeniería de software](https://aaramirez.github.io/desarrollo-de-aplicaciones/05-patrones-gof.html).

> **En la práctica.** **Un tipo propio que cuida el dinero.** En los sistemas de facturación y contabilidad, un monto no es un número cualquiera: tiene una moneda, una cantidad exacta de decimales y reglas, como «nunca negativo» o «no se suma con otra moneda». Los equipos lo escriben como un tipo propio, a menudo una clase de datos inmutable, para que esas reglas se comprueben en un solo lugar en vez de repetirse en cada pantalla. Es la misma razón por la que el `Gasto` del proyecto usa `Decimal` y una `dataclass` congelada: lo que se arma mal falla al crearse, en el sitio donde nació el problema, y no cuarenta funciones después.

## Lo que te llevas

**Modelar los datos del problema con tipos que tengan nombre.** Una **clase** es el molde y un **objeto** es una pieza hecha con él: `class Gasto` dice qué campos tiene un gasto y qué sabe hacer, y cada `Gasto(…)` es un objeto con sus propios datos. `__init__` pone los datos al crear, `self` es el objeto mismo y se escribe como primer parámetro de cada método. Los **atributos** guardan datos (`cafe.monto`) y los **métodos** hacen cosas (`cafe.es_del_mes(…)`). `__str__` es el texto para quien lee y `__repr__` el texto para quien programa. Los **métodos especiales** conectan tus objetos con el lenguaje: `__eq__` y `__lt__` para comparar, `__len__` y `__iter__` para contar y recorrer, `__add__` para sumar. El decorador `@dataclass` escribe `__init__`, `__repr__` y `__eq__` desde la lista de campos, y con `frozen=True` impide cambiar un objeto ya creado y permite usarlo en conjuntos. Y como los campos están declarados, un nombre mal escrito falla al crear el objeto, no tarde y lejos como en un diccionario. La herencia se usa poco en Python: la clase hija parte de la madre y es un caso de ella, como pasará con los errores del capítulo 10. En el capítulo siguiente repartes todo esto en archivos: módulos y paquetes.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre una clase y un objeto?**
  Respuesta: La clase es el molde: dice qué campos y métodos tiene algo. El objeto es una pieza hecha con ese molde, con sus propios valores. De una clase salen tantos objetos como quieras.
- **En `def es_del_mes(self, mes)`, ¿para qué sirve `self` y por qué no se pasa al llamar `cafe.es_del_mes("2026-12")`?**
  Respuesta: `self` es el objeto sobre el que se llama el método. Python lo pasa solo: pone como primer argumento el objeto que está a la izquierda del punto, `cafe`.
- **Tienes `print(cafe)` y `print([cafe])`. ¿Qué método especial usa cada uno?**
  Respuesta: El primero usa `__str__` (texto para quien lee). El segundo muestra el contenido de la lista con `__repr__` (texto para quien programa) de cada elemento.
- **Dos gastos con los cuatro datos iguales dan `a == b` en `True` y `a is b` en `False`. ¿Por qué?**
  Respuesta: `==` pregunta si son iguales según `__eq__`, aquí comparando sus datos. `is` pregunta si son exactamente el mismo objeto en memoria, y son dos objetos distintos.
- **¿Qué métodos escribe `@dataclass` por ti?**
  Respuesta: `__init__`, `__repr__` y `__eq__` (y, con `frozen=True`, también `__hash__` y un `__setattr__` que impide cambiar los campos).
- **Escribes `Gasto(fecha=…, mnto=…)` con un dataclass. ¿Qué pasa, y por qué es mejor que con un diccionario?**
  Respuesta: Falla al instante con `TypeError: … unexpected keyword argument 'mnto'`, en la línea donde se creó el objeto y con el nombre del campo equivocado. Un diccionario habría aceptado la clave mal escrita, y el error saldría más tarde o nunca.
- **Si `GastoFijo` hereda de `Gasto`, ¿qué da `isinstance(internet, Gasto)` y qué `isinstance(cafe, GastoFijo)`?**
  Respuesta: `True` y `False`: un gasto fijo es un gasto, pero un gasto cualquiera no es un gasto fijo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un decorador (*decorator*) y qué hace `@dataclass` con la clase que está debajo?
   Pista: busca «PEP 318 decorators» y «qué es un decorador en Python».
2. Con `@property` también se puede definir un *setter*, que se ejecuta al asignar `objeto.mes = …`. ¿Cómo se escribe y por qué en Python no se usan getters y setters para todo, como en otros lenguajes?
   Pista: busca «property setter Python» y «Python getters and setters unpythonic».
3. Python no hace cumplir las anotaciones de tipo al correr. ¿Cómo las revisa `mypy` antes de correr, y qué errores encuentra que una prueba no vería?
   Pista: busca «mypy getting started».
4. ¿Qué hace `slots=True` en un dataclass y cuándo conviene?
   Pista: busca «dataclass slots Python 3.10».
5. ¿Por qué un objeto con `__eq__` y sin `__hash__` no se puede meter en un conjunto?
   Pista: busca «hashable Python __hash__ __eq__» y recuerda cómo funcionan las tablas hash en el curso de Algoritmos.

## Para saber más

### Para saber más

- [Clases en el tutorial de Python](https://docs.python.org/es/3/tutorial/classes.html) · el capítulo oficial sobre clases, atributos, métodos y herencia, en español
- [El módulo dataclasses](https://docs.python.org/es/3/library/dataclasses.html) · @dataclass, field, replace y todas las opciones, en español
- [Nombres de métodos especiales](https://docs.python.org/es/3/reference/datamodel.html#special-method-names) · la lista completa de los métodos con doble guion bajo, en español
- [PEP 557: clases de datos](https://peps.python.org/pep-0557/) · la propuesta que agregó dataclass en Python 3.7, en inglés
- [Python Tutor](https://pythontutor.com/) · dibuja las clases y los objetos como cajas con flechas mientras el programa corre, en inglés

---

# Módulos, paquetes y la biblioteca estándar

*El registro de gastos creció: tiene su tipo Gasto, sus totales, su lectura de archivo. Todo en un solo archivo se vuelve difícil de leer y de cambiar. Este capítulo lo reparte en tres archivos que se importan entre sí, y enseña lo que hay detrás de la palabra import: qué es un módulo, para qué sirve if __name__ == "__main__", cómo se agrupan los módulos en un paquete, en qué carpetas busca Python y por qué un archivo tuyo llamado random.py rompe cosas. También muestra lo que Python ya trae instalado (math, random, datetime, statistics, pathlib) y cómo evitar que dos módulos se esperen el uno al otro para siempre.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-python/07-modulos-y-paquetes.html.

Hasta el capítulo 6, el registro de gastos cabía en un solo archivo: una clase `Gasto`, unas funciones de totales, un poco de formato. Con cada capítulo seguirá creciendo, y llega un momento en que buscar una función entre cientos de líneas cuesta más que escribirla. Este capítulo resuelve ese problema repartiendo el registro en tres archivos con una responsabilidad cada uno, y deja a mano todo lo que Python ya trae escrito para no repetirlo. El código está en la carpeta `cap07_modulos_y_paquetes` del proyecto [gastos.zip](https://aaramirez.github.io/programacion-python/gastos.zip); los entornos y los paquetes de terceros llegan en el [capítulo 8](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html).

## Un módulo es un archivo: `import` y `from ... import`

> **Imagínalo así.** Un taller con un mueble de cajones. En un cajón van los destornilladores, en otro las llaves, en otro los clavos. Cuando necesitas un destornillador no fabricas uno: abres el cajón y lo tomas. Si el taller tuviera todo mezclado en una sola caja, encontrar algo sería una búsqueda cada vez. Un **módulo** (*module*) es un cajón: un archivo de Python con herramientas relacionadas, que otros archivos abren con `import`.

Cualquier archivo que termina en `.py` es un módulo, y su nombre es el del archivo sin la extensión. Este, `mi_formato.py`, guarda lo necesario para escribir un monto como se escribe en español:

```
from decimal import Decimal

print(f"(se ejecuta mi_formato.py; __name__ vale {__name__!r})")

MONEDA = "USD"

def formatear(monto: Decimal) -> str:
    """Un monto como 1.234,50 USD."""
    texto = f"{monto:,.2f}"  # 1,234.50
    return texto.replace(",", "_").replace(".", ",").replace("_", ".") + " " + MONEDA
```

El `print` de la segunda línea está ahí para que veas cuándo se ejecuta el archivo. Otro archivo lo usa con `import`, que en español es **importar** (*to import*): traer un módulo a tu programa. Hay tres formas, y todas dejan un nombre en tu programa:

```
import mi_formato
from mi_formato import formatear
import mi_formato as mf  # otra etiqueta para el mismo módulo

print(mi_formato.formatear(Decimal("45.10")))
print(formatear(Decimal("1234.5")))
print(mf is mi_formato)
```

```
(se ejecuta mi_formato.py; __name__ vale 'mi_formato')
45,10 USD
1.234,50 USD
True
```

Lee la salida con calma. La línea entre paréntesis aparece **una sola vez**, aunque el módulo se importó tres veces. La primera vez que ves `import mi_formato`, Python busca el archivo, lo **ejecuta** de arriba abajo (por eso corre el `print` y se define `formatear`) y guarda el resultado en un diccionario llamado `sys.modules`. Las importaciones siguientes encuentran el módulo ahí y devuelven el mismo objeto, sin volver a ejecutar nada. Por eso `mf is mi_formato` da `True`: son dos etiquetas para un solo objeto, como las etiquetas del capítulo 2.

*Diagrama: **Tres formas de traer un módulo.** A la izquierda, las tres líneas de código; al centro, el nombre que cada una deja en tu programa; a la derecha, el objeto módulo `mi_formato`, que guarda dos nombres: `MONEDA` y `formatear`. `import mi_formato` deja el nombre `mi_formato`, que apunta al módulo entero (se usa `mi_formato.formatear(x)`). `from mi_formato import formatear` deja el nombre `formatear`, que apunta directo a la función. `import mi_formato as mf` deja `mf`, otra etiqueta para el mismo módulo. El archivo se ejecuta solo la primera vez.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/07-modulos-y-paquetes.html#07-diagrama-1))

Un módulo es un objeto más, como todo en Python (capítulo 2): `type(mi_formato)` da `<class 'module'>`, y sus nombres son sus atributos. `import mi_formato` te obliga a escribir el nombre del módulo cada vez, y eso es una ventaja: al leer `mi_formato.formatear` sabes de dónde viene la función. `from mi_formato import formatear` es más corto, pero el nombre `formatear` queda suelto y quien lea el programa tiene que buscar de dónde llegó. Con pocos nombres y bien elegidos funciona bien; con muchos, conviene el `import` a secas.

Hay una tercera tentación, `from mi_formato import *`, que trae todos los nombres de golpe. La guía de estilo oficial, la **PEP 8** (*Python Enhancement Proposal*, propuesta de mejora de Python número 8), pide evitarla: no se sabe qué nombres entraron, y un nombre del módulo puede tapar sin aviso otro tuyo. La misma guía pide un orden en los `import`: al principio del archivo, en tres grupos separados por una línea en blanco, primero los de la biblioteca estándar, después los de terceros y por último los de tu propio proyecto. Los verás así en todo el código de este curso.

### En otros lenguajes

La misma idea en JavaScript, con los módulos de ECMAScript (`import` y `export`):

```
// formato.js
export const MONEDA = "USD";
export function formatear(monto) { return `${monto.toFixed(2)} ${MONEDA}`; }

// programa.js
import { formatear } from "./formato.js";        // trae solo ese nombre
import * as formato from "./formato.js";         // trae el módulo entero con una etiqueta
```

Se parecen en lo esencial: un archivo es una unidad, se ejecuta una vez y se importa por nombre. La diferencia es que en JavaScript hay que declarar con `export` qué sale del archivo; en Python, todo nombre que no empieza con guion bajo es importable. Más sobre JavaScript en su [curso](https://aaramirez.github.io/javascript/temario.html).

## `if __name__ == "__main__"`

Un archivo de Python sirve para dos cosas: como programa, que se corre (`python mi_formato.py`), y como módulo, que otros importan. A veces un mismo archivo hace las dos, y hace falta saber cuál de las dos está pasando.

> **Imagínalo así.** Una cafetera con un botón de demostración. Si la enciendes sola, sobre el mostrador, hace la demostración: sirve un café de prueba. Si la instalas como una pieza dentro de una máquina más grande, nadie quiere que cada vez que la máquina arranque la cafetera sirva cafés de prueba. La cafetera necesita saber si está sola o instalada. Python se lo dice con el nombre del módulo.

Cada módulo tiene un atributo `__name__`, el nombre con que Python lo conoce. Si el archivo se **importa**, `__name__` vale el nombre del módulo (`"mi_formato"`). Si el archivo se **corre directamente** como programa, Python lo llama `"__main__"`, que viene de *main*, «principal». Con eso se escribe la condición que separa los dos usos, al final de `mi_formato.py`:

```
if __name__ == "__main__":
    print(formatear(Decimal("1234.5")))
```

```
(se ejecuta mi_formato.py; __name__ vale '__main__')
1.234,50 USD
```

Esa es la salida de `python cap07_modulos_y_paquetes/mi_formato.py`: el módulo corrido como programa. Cuando otro archivo lo importa, la condición es falsa y el bloque no corre: solo se define `formatear`. Así un archivo puede traer su propia demostración o su programa principal sin molestar a quien lo importa. Es el **punto de entrada** (*entry point*) del archivo.

*Diagrama: **Un mismo archivo, dos usos.** Arriba, `mi_formato.py` con `formatear` y, al final, `if __name__ == "__main__"`. A la izquierda, se corre directamente con `python mi_formato.py`: `__name__` vale `"__main__"`, la condición es cierta y se imprime `1.234,50 USD`. A la derecha, otro archivo lo importa con `import mi_formato`: `__name__` vale `"mi_formato"`, la condición es falsa y la prueba no corre.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/07-modulos-y-paquetes.html#07-diagrama-2))

El archivo que tú corres es siempre `__main__`, sin importar qué importe. El programa `02_el_nombre.py` lo muestra:

```
import mi_formato

print("este archivo:", __name__)
print("el módulo importado:", mi_formato.__name__)
```

```
(se ejecuta mi_formato.py; __name__ vale 'mi_formato')
este archivo: __main__
el módulo importado: mi_formato
```

La costumbre es poner el programa principal en una función `main()` y llamarla debajo de esta condición. Así se hace en el programa final del curso, y `python -m registro` (el [capítulo 11](https://aaramirez.github.io/programacion-python/11-proyecto-final.html)) corre el archivo `__main__.py` de un paquete.

### Práctica (en la terminal): Corre el mismo archivo de dos maneras

Necesitas Python 3.11 o más nuevo y el proyecto `gastos` ([gastos.zip](https://aaramirez.github.io/programacion-python/gastos.zip)), descomprimido, con una terminal abierta en su carpeta raíz.

```
# Windows
py cap07_modulos_y_paquetes/mi_formato.py
py cap07_modulos_y_paquetes/02_el_nombre.py

# macOS y Linux
python3 cap07_modulos_y_paquetes/mi_formato.py
python3 cap07_modulos_y_paquetes/02_el_nombre.py
```

1. Corre el primer comando y lee las dos líneas que imprime.
2. Corre el segundo y compara lo que vale `__name__` en las dos líneas con lo que valía en el paso anterior.
3. Abre `cap07_modulos_y_paquetes/mi_formato.py` en un editor de texto, cambia `"1234.5"` por `"99.9"`, guarda y repite el primer comando.

**Qué observar:** el primer comando imprime `(se ejecuta mi_formato.py; __name__ vale '__main__')` y `1.234,50 USD`. El segundo imprime la línea de carga con `'mi_formato'`, sin la de `1.234,50 USD` (la condición era falsa), y después los dos nombres: `__main__` para el archivo que corriste y `mi_formato` para el importado. Tras el cambio del paso 3, el primer comando muestra `99,90 USD`. El archivo es el mismo, y cada uso ve un `__name__` distinto.

## Paquetes: carpetas con módulos y `__init__.py`

Cuando los módulos son muchos, un cajón por herramienta ya no alcanza: se necesitan cajoneras, con una etiqueta que diga qué hay en cada una.

> **Imagínalo así.** Un archivador de oficina. Cada carpeta del archivador junta hojas de un mismo tema, y la carpeta tiene una portada que dice qué contiene y, si hace falta, un resumen de lo más usado. Un **paquete** (*package*) es una carpeta de módulos; su portada es el archivo `__init__.py`.

Un paquete es una carpeta con módulos adentro y un archivo `__init__.py`, que se ejecuta cuando alguien importa el paquete. Puede estar vacío, o servir de portada: importar ahí los nombres más usados para que quien use el paquete no tenga que saber en qué archivo vive cada uno. (Desde Python 3.3 una carpeta sin `__init__.py` también se puede importar, como paquete de espacio de nombres; lo normal sigue siendo escribirlo.) El registro de gastos se reparte así en el paquete `misgastos`, que es la versión del capítulo (el proyecto final, en el capítulo 11, usa `registro`):

- `modelo.py`: el tipo `Gasto` y las categorías, lo que todos necesitan.
- `almacen.py`: leer los gastos de un archivo **CSV** (*comma-separated values*, valores separados por comas: texto con una línea por fila y las columnas separadas por comas).
- `reportes.py`: totales y formato.

El módulo `almacen.py` lee el archivo con `pathlib` (que verás en la sección de la biblioteca estándar) y arma los gastos con el tipo `Gasto`, que está en `modelo.py`:

```
from datetime import date
from decimal import Decimal
from pathlib import Path

from .modelo import Gasto

def leer_csv(ruta: Path) -> list[Gasto]:
    """Todos los gastos del archivo, en una lista."""
    lineas = Path(ruta).read_text(encoding="utf-8").splitlines()
    gastos = []
    for linea in lineas[1:]:  # la primera línea es el encabezado
        fecha, descripcion, categoria, monto = linea.split(",")
        gastos.append(Gasto(date.fromisoformat(fecha), descripcion, categoria, Decimal(monto)))
    return gastos
```

`read_text` lee un archivo entero como texto, y `encoding="utf-8"` evita que las tildes de «Café» se estropeen en Windows; el [capítulo 9](https://aaramirez.github.io/programacion-python/09-archivos.html) explica los archivos y la codificación. Lo nuevo está en la línea `from .modelo import Gasto`. El punto delante de `modelo` significa «en esta misma carpeta»: es una **importación relativa** (*relative import*). La forma completa, `from misgastos.modelo import Gasto`, se llama **importación absoluta** (*absolute import*) y también funciona. Un punto es la carpeta actual y dos puntos son la de arriba. La guía de estilo recomienda las absolutas y acepta las relativas dentro de un paquete; este curso usa las relativas entre archivos hermanos. Las relativas solo funcionan dentro de un paquete: en un archivo que corres directamente, dan error.

El `__init__.py` de `misgastos` es la portada. Importa lo más usado y declara con `__all__` qué nombres ofrece el paquete:

```
from .almacen import leer_csv
from .modelo import CATEGORIAS, Gasto
from .reportes import formatear, por_categoria, total

__all__ = ["CATEGORIAS", "Gasto", "leer_csv", "formatear", "por_categoria", "total"]
```

Gracias a la portada, el programa principal escribe `from misgastos import leer_csv, total` sin saber en qué archivo vive cada función. `03_el_paquete.py` hace el recorrido completo:

```
from pathlib import Path

import misgastos
from misgastos import formatear, leer_csv, por_categoria, total

gastos = leer_csv(Path("datos") / "gastos.csv")
print(f"{len(gastos)} gastos, total {formatear(total(gastos))}")
for categoria, monto in por_categoria(gastos).items():
    print(f"{categoria:<12}{formatear(monto):>14}")
print(misgastos.__name__, "->", misgastos.modelo.__name__)
```

```
12 gastos, total 275,99 USD
comida          129,25 USD
casa             75,94 USD
transporte       31,40 USD
ocio             30,50 USD
salud             8,90 USD
misgastos -> misgastos.modelo
```

Los nombres con puntos, como `misgastos.modelo`, son la dirección del módulo dentro del paquete: el paquete, un punto, el módulo. Y hay una regla que conviene mirar en la figura: las flechas de importación nunca deben volver hacia atrás. `modelo.py` no importa a nadie de la casa, y los demás se apoyan en él.

*Diagrama: **Un paquete y su mapa de importaciones.** A la izquierda, el árbol de carpetas: `cap07_modulos_y_paquetes` con el programa `03_el_paquete.py` y la carpeta `misgastos` con `__init__.py`, `modelo.py`, `almacen.py` y `reportes.py`. A la derecha, las flechas van de quien importa a lo importado: el programa importa el paquete; el `__init__.py` importa los tres módulos; `almacen.py` y `reportes.py` importan a `modelo.py`. De `modelo.py` no sale ninguna flecha: es la base, y por eso no hay ciclos.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/07-modulos-y-paquetes.html#07-diagrama-3))

> **Laboratorio interactivo: Divide el registro de gastos en tres archivos y mira el mapa de quién importa a quién**
>
> El registro de gastos ya está repartido en el paquete `misgastos`: `modelo.py`, `almacen.py` y `reportes.py`, más el `__init__.py` y un programa principal. Elige un archivo en las pestañas y edítalo. A la derecha, el mapa de importaciones se redibuja con cada letra que escribes: una flecha por cada `import` que dice quién importa a quién. Pulsa «Ejecutar» para correr el programa con Python de verdad. Tres botones cambian el ejemplo: «Estado inicial», «Provocar un ciclo» (hace que `modelo.py` importe a `reportes.py`: el mapa marca la flecha que cierra el ciclo y Python avisa con un `ImportError`) y «Mover `formatear` a `formato.py`» (crea un cuarto archivo y deshace el ciclo).
>
> Cada letra que escribes redibuja el mapa de importaciones. «Ejecutar» corre el programa con Python de verdad, con los archivos como estén en las pestañas.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/07-modulos-y-paquetes.html#07-lab-2

## Dónde busca Python los módulos: `sys.path`

Cuando escribes `import misgastos`, ¿cómo sabe Python en qué carpeta está? Se lo dice una lista.

> **Imagínalo así.** Buscas la llave del auto. Primero miras en tus bolsillos, que es lo más cercano. Después en el cajón de la entrada, donde la familia guarda lo de uso común. Por último en el armario de las cosas guardadas. Revisas en ese orden, y la primera llave que aparece es la que usas: no sigues buscando. Si no aparece en ningún lado, «no encuentro la llave». Python busca igual.

La lista se llama `sys.path`, la **ruta de búsqueda** (*search path*): las carpetas donde Python busca módulos, en orden. Antes de recorrerla, `import` mira en `sys.modules`, la memoria de lo ya importado. Si no está, recorre `sys.path` carpeta por carpeta, y **la primera que tiene el módulo gana**. Si ninguna lo tiene, el error es `ModuleNotFoundError: No module named '…'`. El programa `04_donde_busca_python.py` imprime la lista y dice dónde está cada módulo. Esta es su salida en Windows, con Python 3.12 y un **entorno virtual** (*virtual environment*) activo (en tu computador cambian los nombres y el orden de las últimas carpetas):

```
sys.path, carpeta por carpeta:
  0  cap07_modulos_y_paquetes
  1  python312.zip
  2  DLLs
  3  Lib
  4  Python312
  5  .venv
  6  site-packages
dónde está cada módulo:
  mi_formato cap07_modulos_y_paquetes
  misgastos  misgastos
  pathlib    Lib
  math       built-in
```

Son cuatro tipos de carpeta, en este orden:

1. **La posición 0, la carpeta del programa que corres** (aquí, `cap07_modulos_y_paquetes`, porque el programa está ahí). Por eso `mi_formato` y `misgastos` se encuentran: están al lado de `04_donde_busca_python.py`. Cuando no corres un archivo sino un texto con `python -c`, la posición 0 es una cadena vacía, que significa «la carpeta desde donde abriste la terminal».
2. Las carpetas de la **variable de entorno** (*environment variable*) `PYTHONPATH`, si existe, que van justo después de la posición 0 y antes de las de la biblioteca. Casi nunca se usa; las variables de entorno se explican en [Línea de comandos y PowerShell](https://aaramirez.github.io/linea-de-comandos/10-entorno-y-programas.html).
3. **La biblioteca estándar**, la carpeta `Lib` (y compañeras como `DLLs` y `python312.zip` en Windows): los módulos que Python trae. `pathlib` está aquí. Algunos, como `math`, vienen metidos en el propio intérprete y por eso dicen `built-in`.
4. **`site-packages`**, donde `pip` instala los **paquetes de terceros** (*third-party packages*). Con un entorno virtual activo, es la carpeta de ese entorno; el capítulo 8 lo explica.

En Windows aparecen además las carpetas raíz de la instalación (`Python312`) y del entorno (`.venv`); no cambian lo que sigue.

*Diagrama: **Cómo busca Python un módulo.** `import random` primero consulta `sys.modules`: si ya está, lo usa y termina. Si no, recorre `sys.path` en orden: la posición 0 (la carpeta de tu programa), después la biblioteca estándar y al final `site-packages`. En cada carpeta pregunta si está `random.py`; la primera que lo tiene gana y Python deja de buscar. Si ninguna lo tiene: `ModuleNotFoundError: No module named 'random'`. Al costado, la advertencia: un `random.py` tuyo en la posición 0 gana y tapa al de la biblioteca estándar.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/07-modulos-y-paquetes.html#07-diagrama-4))

Esa regla de «la primera gana» tiene una consecuencia práctica que sorprende a casi todos. Como la carpeta de tu programa va primero, **un archivo tuyo con el nombre de un módulo de la biblioteca estándar lo tapa**. Se llama **sombra** (*shadowing*). Si guardas un archivo `random.py` junto a tu programa e importas `random`, Python encuentra el tuyo en la posición 0 y nunca llega al de la biblioteca estándar. Lo comprobé en Python 3.12: un programa que hace `import random` y `random.choice([1, 2])` junto a un `random.py` propio termina con `AttributeError: module 'random' has no attribute 'choice'`. Desde Python 3.13 el mensaje agrega una pista: «considera renombrar ese archivo, porque tiene el mismo nombre que un módulo de la biblioteca estándar». La defensa es simple: no nombres tus archivos `random.py`, `math.py`, `csv.py`, `json.py` ni `statistics.py`. Si un error dice que un módulo conocido «no tiene» una función que debería tener, mira si hay un archivo tuyo con su nombre.

> **Laboratorio interactivo: Dónde busca Python: escribe un `import` y sigue la búsqueda por las carpetas hasta encontrar el módulo**
>
> Un programa de ejemplo con sus carpetas: la del programa, la biblioteca estándar y `site-packages`, cada una con sus módulos. Escribe un nombre o elige uno de la lista (`math`, `misgastos.modelo`, `pytest`, `no_existe`…) y pulsa «Importar»: la búsqueda recorre las carpetas en orden, se detiene en la primera que lo tiene y dice cuál fue. Marca la casilla «Agregar un `random.py` mío» y vuelve a importar `random` para ver cómo la sombra gana. Abajo, el mismo tipo de búsqueda con Python de verdad. El laboratorio simula las carpetas con una lista de ejemplo; las respuestas de la parte de abajo vienen del intérprete.
>
> Simula la búsqueda con las carpetas de ejemplo de la sección. Las respuestas de la parte de abajo vienen de Python de verdad.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/07-modulos-y-paquetes.html#07-lab-1

### Práctica (en la terminal): Importa el mismo paquete desde dos carpetas distintas

Necesitas el proyecto `gastos` y una terminal abierta en su carpeta raíz. Los comandos usan la opción `-c`, que corre un texto como programa; las comillas de afuera van como se muestran.

```
# Windows
py -c "import misgastos"
cd cap07_modulos_y_paquetes
py -c "import misgastos; print(misgastos.__name__)"
cd ..

# macOS y Linux
python3 -c "import misgastos"
cd cap07_modulos_y_paquetes
python3 -c "import misgastos; print(misgastos.__name__)"
cd ..
```

1. Corre el primer comando desde la raíz del proyecto y lee la última línea del error.
2. Entra a la carpeta del capítulo y corre el segundo comando.
3. Vuelve a la raíz con el último comando, y desde ahí corre `04_donde_busca_python.py` (`py cap07_modulos_y_paquetes/04_donde_busca_python.py` en Windows, o `python3 cap07_modulos_y_paquetes/04_donde_busca_python.py` en macOS y Linux). Mira la posición 0 de la lista.

**Qué observar:** el primer comando termina con `ModuleNotFoundError: No module named 'misgastos'`. Con `-c`, la posición 0 es la carpeta donde estás, y `misgastos` no está en la raíz del proyecto, sino dentro de `cap07_modulos_y_paquetes`. El segundo comando imprime `misgastos`: desde la carpeta del capítulo, la posición 0 sí la contiene. En el paso 3 pasa lo contrario: aunque estás en la raíz, la posición 0 es la carpeta del *programa* (`cap07_modulos_y_paquetes`), no la tuya. Lo que cuenta no es dónde estás, sino cómo corres Python.

## La biblioteca estándar: `math`, `random`, `datetime`, `statistics`, `pathlib`

Lo que va en `Lib` no es poca cosa. Python se presenta con la idea de que viene con «pilas incluidas» (*batteries included*): una **biblioteca estándar** (*standard library*) con módulos para trabajar con números, fechas, archivos, texto, formatos de datos y más, que se importan sin instalar nada. Antes de buscar un paquete de terceros, vale la pena mirar si la biblioteca estándar ya lo resuelve.

> **Imagínalo así.** La cocina de un departamento amoblado: viene con estufa, nevera, ollas y cuchillos. No trae todo lo imaginable (si quieres una batidora, la compras), pero para cocinar lo de todos los días no necesitas salir a ninguna tienda. La biblioteca estándar es esa cocina equipada.

Estos cinco módulos aparecen en casi todo programa. El archivo `05_biblioteca_estandar.py` los usa con los gastos de diciembre (los de los capítulos 1 y 2):

```
import math
import random
import statistics
from datetime import date, timedelta
from pathlib import Path

diciembre = [45.10, 6.40, 14.20, 18.50, 3.20]
print("math:", math.ceil(sum(diciembre)), math.isclose(0.1 + 0.2, 0.3))
print("statistics:", round(statistics.mean(diciembre), 2), statistics.median(diciembre))

random.seed(7)
primero = random.random()
random.seed(7)
print("random: la misma semilla da lo mismo:", random.random() == primero)

primero_de_noviembre = date.fromisoformat("2026-11-03")
ultimo = date(2026, 12, 7)
print("datetime:", (ultimo - primero_de_noviembre).days, "días;", ultimo + timedelta(days=30))

ruta = Path("datos") / "gastos.csv"
print("pathlib:", ruta.name, ruta.suffix, ruta.parent, ruta.exists())
```

```
math: 88 True
statistics: 17.48 14.2
random: la misma semilla da lo mismo: True
datetime: 34 días; 2027-01-06
pathlib: gastos.csv .csv datos True
```

- **`math`**: las funciones matemáticas. `math.ceil` redondea hacia arriba (87,4 USD pasan a 88), y `math.isclose` compara decimales con tolerancia: `0.1 + 0.2` no es igual a `0.3` (capítulo 2), pero sí están «cerca». Trae también `sqrt`, `floor`, `pi`, `log` y las funciones trigonométricas.
- **`statistics`**: el promedio y la mediana sin escribir el bucle. El promedio de diciembre es 17,48 USD, el mismo que sale de `sum(diciembre) / len(diciembre)`, y la mediana, el valor del medio de la lista ordenada, es 14,20 USD. Con montos `Decimal` el resultado también es `Decimal`: `statistics.mean` de los cinco montos como `Decimal("45.10")`, `Decimal("6.40")`… da `Decimal('17.48')`. También trae la desviación estándar (`stdev`) y la moda.
- **`random`**: números al azar. Son **pseudoaleatorios** (*pseudorandom*): los produce una fórmula a partir de un número inicial, la **semilla** (*seed*). Con la misma semilla sale siempre la misma secuencia, y eso sirve para que una prueba con azar se pueda repetir. No sirven para contraseñas ni claves: para eso hay otro módulo, `secrets`.
- **`datetime`**: fechas y horas. `date.fromisoformat("2026-11-03")` convierte el texto de la fecha en un objeto `date` (el que usa `Gasto`), la resta de dos fechas da un `timedelta` (34 días entre el primer y el último gasto del ejemplo) y `timedelta(days=30)` suma un intervalo. Con `date.today()` obtienes el día de hoy.
- **`pathlib`**: rutas de archivos como objetos. El operador `/` junta las partes con el separador de cada sistema (`Path("datos") / "gastos.csv"` funciona igual con `\` en Windows que con `/` en macOS y Linux), y trae `.name`, `.suffix`, `.parent`, `.exists()` y `.read_text()`. El capítulo 9 lo usa a fondo.

No necesitas memorizar nada de esto. Lo que cuenta es el hábito de buscar primero: la lista completa está en la [referencia de la biblioteca estándar](https://docs.python.org/es/3/library/index.html), y en la terminal, `help(math.ceil)` o `dir(math)` dicen qué trae un módulo. Esta misma biblioteca es la que usa el proyecto: `csv`, `json`, `decimal`, `collections`, `itertools`, `dataclasses`, `argparse` y `unittest` son estándar, y por eso el registro de gastos no necesita instalar nada para funcionar. Solo las pruebas piden pytest, un paquete de terceros, y se instala con `pip` (capítulo 8).

> **En la práctica.** **Un paquete de verdad: mira dentro de tu Python.** La biblioteca estándar está hecha de módulos y paquetes como los de este capítulo, y se puede leer. En la carpeta `Lib` de tu instalación hay un paquete `json`: una carpeta con `__init__.py` (la portada, que define `dumps` y `loads`), `decoder.py`, `encoder.py` y `scanner.py`, repartidos por responsabilidad. En Windows con Python 3.12, `Lib\json` tiene justamente esos archivos y `tool.py`. Puedes encontrar la carpeta con `import json; print(json.__file__)`. Los proyectos reales siguen la misma idea que el registro de gastos: un paquete con módulos pequeños, y una portada que decide qué se ofrece al resto.

## Importaciones circulares y cómo evitarlas

Un paquete bien repartido tiene una dirección: unos módulos se apoyan en otros, y no al revés. Cuando dos módulos se necesitan el uno al otro, aparece un problema que casi todo el que reparte código se encuentra.

> **Imagínalo así.** Dos amigos que quedan en una puerta con dos cerraduras. Cada uno tiene la llave de la cerradura del otro, y cada uno espera que el otro abra primero. Ninguno puede entrar hasta que el otro lo haga, y ninguno lo hace. Una **importación circular** (*circular import*) es eso: `modelo.py` necesita algo de `reportes.py` para terminar de cargarse, y `reportes.py` necesita algo de `modelo.py`.

Suponte que quieres que un gasto se imprima con su monto ya formateado: `print(gasto)` debería mostrar «Café: 3,20 USD». Para eso `modelo.py` necesita `formatear`, que está en `reportes.py`, y a la vez `reportes.py` ya importa `Gasto` de `modelo.py` para anotar sus tipos:

```
# ciclo_gastos/modelo.py
from .reportes import formatear  # modelo importa a reportes...

@dataclass(frozen=True)
class Gasto:
    ...

# ciclo_gastos/reportes.py
from .modelo import Gasto  # ...y reportes importa a modelo: un ciclo
```

El programa `06_ciclo_que_falla.py` solo hace `import ciclo_gastos.modelo`, y termina así:

```
ImportError: cannot import name 'Gasto' from partially initialized module 'ciclo_gastos.modelo' (most likely due to a circular import)
```

Python lo dice casi con todas las letras: «no puedo importar el nombre `Gasto` de un módulo **parcialmente inicializado**, probablemente por una importación circular». Para entender qué pasó, sigue los pasos. Python empieza a ejecutar `modelo.py` de arriba abajo; en su primera línea importa `reportes`, y salta a ejecutar `reportes.py`; allí, la primera línea pide `Gasto` a `modelo`, que todavía no llegó a la línea donde define la clase, porque estaba esperando a que termine el `import`. El nombre no existe todavía, y el `import` falla. La [documentación oficial](https://docs.python.org/3/faq/programming.html) (preguntas frecuentes de programación) describe el mismo mecanismo.

*Diagrama: **Un ciclo de importaciones y su arreglo.** A la izquierda, `modelo.py` pide `formatear` a `reportes.py` y `reportes.py` pide `Gasto` a `modelo.py`. Al importar `modelo`, Python salta a `reportes`, que pide `Gasto` a un `modelo` que aún no terminó de ejecutarse, y falla con `ImportError`. A la derecha, la salida: `formatear` pasa a un tercer módulo, `formato.py`, que no importa a nadie. `modelo.py` importa `formato`, y `reportes.py` importa `modelo` y `formato`: todas las flechas llegan a `formato.py` y no hay ciclo.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/07-modulos-y-paquetes.html#07-diagrama-5))

Hay tres formas de arreglarlo, y no se excluyen:

1. **Reorganizar** para que no haya ciclo. Es la mejor, y casi siempre se puede: lo que los dos módulos necesitan se mueve a un tercero que no importa a ninguno de los dos. Aquí, `formatear` va a un módulo `formato.py`. La carpeta `sin_ciclo_gastos` del proyecto tiene esa versión, y `07_ciclo_resuelto.py` la usa: imprime `Café: 3,20 USD` y `2 gastos, total 5,70 USD`.
2. **Importar dentro de la función** que lo necesita, en lugar de arriba del archivo. El `import` se ejecuta cuando la función se llama, cuando los dos módulos ya terminaron de cargarse. Es un remiendo útil, pero esconde la dependencia: quien lea el archivo no ve del primer vistazo de qué módulos depende.
3. **Importar el módulo y no el nombre**: `import ciclo_gastos.reportes` en lugar de `from .reportes import formatear`, y usar `ciclo_gastos.reportes.formatear(...)` solo dentro de funciones, cuando ya todo cargó. Las preguntas frecuentes de Python recogen esta salida, y la reorganización de la primera como la más sana.

La señal de que tienes un ciclo no es el error: es el dibujo. Si al trazar las flechas de importación entre tus módulos puedes volver al punto de partida siguiéndolas, hay un ciclo, y aunque hoy no falle, mañana, con otro orden de importación, puede fallar. Un paquete sano se dibuja como un árbol que baja: arriba lo que usa a los demás, abajo lo básico que no usa a nadie.

### Práctica (en el navegador): Provoca un ciclo de importaciones y desátalo

Usas el laboratorio «Divide el registro de gastos en tres archivos…», de la sección de paquetes, en esta misma página.

1. Pulsa «Ejecutar» con el programa original y anota lo que imprime.
2. Pulsa «Provocar un ciclo». Mira el mapa y busca la flecha marcada en rojo, y luego pulsa «Ejecutar».
3. Pulsa «Mover `formatear` a `formato.py`», mira cómo cambia el mapa y ejecuta otra vez.
4. Elige la pestaña `formato.py` y agrega como primera línea `from .modelo import Gasto` (aunque no se use). Mira el mapa y ejecuta.

**Qué observar:** el paso 1 imprime `12 gastos, total 275,99 USD`. En el paso 2 el mapa marca el ciclo entre `modelo.py` y `reportes.py`, y Python responde con un `ImportError` que dice «partially initialized module» y «circular import». En el paso 3, las flechas del mapa vuelven a ir todas hacia abajo, con `formato.py` en el fondo, y el programa imprime el total y una línea más: `Mercado: 42,30 USD`. En el paso 4 el ciclo reaparece, ahora entre `modelo.py` y `formato.py`, aunque el nombre `Gasto` no se use: basta el `import` para que Python ejecute el archivo. La regla es dibujar las flechas: si una puede volver al punto de partida, hay ciclo.

## Lo que te llevas

**Cada archivo con una responsabilidad.** Un módulo es un archivo de Python, y se trae con `import`, que ejecuta el archivo una sola vez y guarda el resultado en `sys.modules`. `if __name__ == "__main__"` separa lo que corre cuando el archivo es el programa de lo que solo se define cuando lo importan. Una carpeta con `__init__.py` es un paquete, y su portada decide qué ofrece. Python busca los módulos en `sys.path`, en orden: la carpeta del programa primero, después la biblioteca estándar y `site-packages`; la primera que lo tiene gana, y por eso un archivo tuyo llamado `random.py` tapa al de Python. La biblioteca estándar (`math`, `random`, `datetime`, `statistics`, `pathlib` y muchos más) resuelve lo de todos los días sin instalar nada. Y las flechas de importación se dibujan hacia abajo: lo común va a un módulo que no importa a nadie, y así no hay ciclos. El registro de gastos ya vive en tres archivos con un mapa claro; falta saber instalar lo que Python no trae, que es el tema del siguiente capítulo.

## Pruébate

### Pruébate

- **Importas dos veces el mismo módulo en el mismo programa. ¿Cuántas veces se ejecuta su archivo y por qué?**
  Respuesta: Una sola. Python guarda el módulo en `sys.modules` la primera vez, y las siguientes importaciones devuelven ese mismo objeto sin volver a ejecutar el archivo.
- **¿Qué vale `__name__` en un archivo que corres con `python archivo.py`, y qué vale en ese mismo archivo cuando otro lo importa?**
  Respuesta: Cuando lo corres vale `"__main__"`. Cuando lo importan vale el nombre del módulo, que es el nombre del archivo sin `.py`.
- **¿Qué diferencia hay entre `import mi_formato` y `from mi_formato import formatear`?**
  Respuesta: La primera deja el nombre del módulo, y la función se llama como `mi_formato.formatear(x)`. La segunda deja el nombre `formatear` suelto, y se llama como `formatear(x)`. En los dos casos el archivo se ejecuta una sola vez.
- **Tu programa hace `import statistics` y falla con `AttributeError: module 'statistics' has no attribute 'mean'`. ¿Qué sospechas y cómo lo compruebas?**
  Respuesta: Que hay un archivo tuyo llamado `statistics.py` junto al programa: está en la posición 0 de `sys.path` y tapa al de la biblioteca estándar. Se comprueba con `print(statistics.__file__)`, que muestra la ruta del módulo que Python eligió.
- **¿Por qué `import misgastos` funciona desde la carpeta del capítulo y falla desde la raíz con `python -c`?**
  Respuesta: Con `-c`, la posición 0 de `sys.path` es la carpeta donde estás, y `misgastos` solo está dentro de `cap07_modulos_y_paquetes`. Desde esa carpeta, la posición 0 sí lo contiene.
- **`modelo.py` importa a `reportes.py` y `reportes.py` importa a `modelo.py`. ¿Qué pasa y cuál es la mejor solución?**
  Respuesta: Falla con `ImportError`, porque cada uno se carga a medias esperando al otro. La mejor solución es reorganizar: lo que ambos necesitan va a un tercer módulo que no importa a ninguno de los dos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es `__all__` en un módulo y qué cambia con `from modulo import *`?
   Pista: busca «Python __all__ import star».
2. ¿Qué guarda la carpeta `__pycache__` que aparece junto a tus módulos y por qué Python la crea?
   Pista: busca «archivos .pyc» y «bytecode de Python».
3. ¿Qué es el archivo `__main__.py` dentro de un paquete y qué pasa cuando corres `python -m nombre_del_paquete`?
   Pista: busca «python -m package __main__.py».
4. ¿Para qué sirve `TYPE_CHECKING` del módulo `typing` y cómo ayuda cuando un ciclo de importaciones existe solo por las anotaciones de tipos?
   Pista: busca «typing TYPE_CHECKING circular import».
5. ¿Qué hace `importlib.reload` y por qué casi nunca se usa en un programa normal?
   Pista: busca «importlib reload» en la documentación de `importlib`.

## Para saber más

### Para saber más

- [Módulos](https://docs.python.org/es/3/tutorial/modules.html) · el capítulo del tutorial oficial sobre módulos, paquetes y sys.path, en español
- [El sistema de importación](https://docs.python.org/es/3/reference/import.html) · la referencia completa de cómo funciona import, en español
- [Un recorrido por la biblioteca estándar](https://docs.python.org/es/3/tutorial/stdlib.html) · los módulos de uso diario con ejemplos, en español
- [PEP 8: importaciones](https://peps.python.org/pep-0008/#imports) · el orden y el estilo de los import en la guía oficial, en inglés
- [¿Cómo puedo tener módulos que se importen entre sí?](https://docs.python.org/3/faq/programming.html) · la pregunta frecuente sobre importaciones circulares (busca el título en la página), en inglés
- [Python Tutor](https://pythontutor.com/) · visualizador gratuito y sin registro que dibuja cada módulo y cada nombre mientras el programa corre, en inglés

---

# Entornos virtuales y paquetes con pip

*El registro de gastos usa solo lo que Python trae, pero sus pruebas necesitan pytest, un paquete que alguien más escribió. Este capítulo enseña a traer paquetes de afuera sin romper nada: instalar Python en tu computador, buscar y instalar con pip desde PyPI, entender por qué dos proyectos que piden versiones distintas del mismo paquete se estorban, y resolverlo con un entorno virtual por proyecto. Termina con requirements.txt, que deja escrito qué necesita el proyecto para que cualquiera lo instale igual, y con pyproject.toml y uv, las herramientas más nuevas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html.

Hasta el capítulo 7, todo lo que usó el registro de gastos venía con Python: `csv`, `decimal`, `pathlib`, `statistics`. Pero el proyecto tiene pruebas, y para correrlas necesita pytest, que no viene con Python. Este capítulo resuelve cómo traer un paquete de afuera y, sobre todo, cómo hacerlo sin que un proyecto le dañe el trabajo a otro. Desde aquí los comandos de terminal suponen el proyecto `gastos` ([gastos.zip](https://aaramirez.github.io/programacion-python/gastos.zip)) descomprimido y una terminal abierta en su carpeta; el código del capítulo está en `cap08_entornos_virtuales`. La terminal en sí (carpetas, comandos, el `PATH`) está en [Línea de comandos y PowerShell](https://aaramirez.github.io/linea-de-comandos/01-que-es-la-terminal.html).

## Instalar Python en tu computador, con los comandos de cada sistema operativo

Hasta ahora el código corrió sobre todo en esta página, dentro del navegador (las prácticas de terminal usaron el Python que ya tenías). Para guardar archivos, correr pruebas y usar paquetes necesitas Python instalado en tu computador. Lo que se instala se llama **intérprete** (*interpreter*): el programa que lee tu código y lo ejecuta, junto con la biblioteca estándar del capítulo anterior.

> **Imagínalo así.** Python en tu computador es como el taller de una carpintería: el edificio con sus máquinas grandes (la sierra, el torno). Se instala una vez. Los bancos de trabajo de cada proyecto, con sus herramientas propias, se arman después dentro del taller; eso son los entornos virtuales de este capítulo.

El curso funciona con **Python 3.11 o más nuevo**. Según el calendario del propio proyecto (en `devguide.python.org/versions`), en diciembre de 2026 tienen soporte las versiones 3.11 a 3.15, y la 3.10 terminó su vida el 1 de octubre de 2026. Conviene instalar la más reciente estable. Cada sistema tiene su manera:

- **Windows.** No trae Python. La documentación oficial recomienda el **Python install manager**, que se baja de `python.org/downloads` o de la tienda Microsoft Store; los dos son idénticos. Después de instalarlo, abre una terminal nueva y escribe `py --version`.
- **macOS.** Baja el instalador `.pkg` de `python.org/downloads`, o instálalo con Homebrew (`brew install python`). El comando se llama `python3`.
- **Linux.** Casi todas las distribuciones ya traen `python3`. En Debian y Ubuntu, `venv` y `pip` vienen en paquetes aparte que hay que pedir con el administrador del sistema.

```
# Windows
py --version
py -m pip --version

# macOS
python3 --version
python3 -m pip --version

# Linux (Debian y Ubuntu)
python3 --version
sudo apt install python3 python3-venv python3-pip
```

`sudo` ejecuta el comando con permisos de administrador: aquí instala Python en todo el sistema, y es la única vez en el capítulo que se usa. Los paquetes de proyecto, más abajo, nunca se instalan con `sudo`.

El primer comando de cada grupo pregunta la versión: debe decir 3.11 o más nueva. El segundo, en Windows y macOS, comprueba que `pip` (la herramienta de este capítulo) está disponible. En Windows el comando es `py` y en macOS y Linux es `python3`; es la única diferencia que verás en todo el capítulo, y desaparece cuando activas un entorno virtual, porque dentro de él el comando es `python` en todos los sistemas.

## Paquetes de terceros: PyPI y `pip install`

> **Imagínalo así.** Una ferretería con catálogo, que además entrega a domicilio. No fabricas el taladro: lo pides por su nombre y su modelo, y el repartidor te lo trae. La ferretería es **PyPI** (*Python Package Index*, índice de paquetes de Python): el almacén público de `pypi.org`, donde cualquier persona publica sus paquetes. El repartidor es **pip**, el instalador de paquetes de Python.

Un **paquete de terceros** (*third-party package*) es el que no escribiste tú ni trae Python: lo escribió otra persona o equipo y está publicado en PyPI. pytest, el que usa el proyecto, es uno. Se instala con una línea:

```
python -m pip install pytest==9.2.0
```

No lo corras todavía: se hace dentro de un entorno virtual, más abajo. Lee el comando por partes. `python -m pip` quiere decir «corre el módulo `pip` con este Python» (en Windows, `py -m pip`). Se escribe así, y no solo `pip`, para asegurarse de que el `pip` instalado es el del mismo Python que usarás después; con varios Pythons en un computador, un `pip` suelto puede instalar en otro. `install` es la acción, `pytest` el nombre del paquete y `==9.2.0` la **versión exacta** que se pide. Sin versión, `pip` trae la más reciente.

pip hace varias cosas por ti, y la figura las ordena. Le pregunta a PyPI qué archivos hay de esa versión, descarga un archivo **wheel** (*wheel*, «rueda»: un paquete ya armado, de extensión `.whl`) y lee de él una lista de lo que el paquete necesita para funcionar, sus **dependencias** (*dependencies*). Esas también las pide a PyPI, y así hasta que no falte nada. Al final, copia todo en la carpeta `site-packages` del entorno, la que viste en el capítulo anterior al final de `sys.path`.

*Diagrama: **Qué hace `pip install`.** Tres participantes con su línea de vida: `pip`, en tu terminal; PyPI, el almacén público, y `site-packages`, la carpeta del entorno donde quedan los paquetes. ① `pip install pytest==9.2.0` pregunta a PyPI qué archivos hay. ② PyPI responde con el archivo y la lista de lo que necesita: colorama, iniconfig, packaging, pluggy y pygments. ③ `pip` pide lo mismo para cada dependencia. ④ PyPI entrega los seis archivos. ⑤ `pip` los instala en `site-packages`. Después, `import pytest` funciona en ese entorno.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html#08-diagrama-1))

Estos son los comandos de uso diario. Todos se escriben con `python -m pip` delante:

| Comando | Qué hace |
|---|---|
| `install nombre==1.2.3` | instala esa versión (con sus dependencias) |
| `install --upgrade nombre` | la actualiza a la más reciente |
| `list` | lista lo instalado en este entorno |
| `show nombre` | dice versión, autor y de qué paquetes depende |
| `uninstall nombre` | lo desinstala (no quita sus dependencias) |

`pip show pytest` termina con una línea que explica por qué se instalaron seis paquetes al pedir uno: `Requires: colorama, iniconfig, packaging, pluggy, pygments` (en Windows; en macOS y Linux no aparece `colorama`). Ese es su árbol de dependencias, y volverás a verlo.

Un aviso de seguridad, porque instalar un paquete es traer código ajeno a tu computador, y su instalación puede ejecutarlo. Instala solo paquetes que conoces, escribe el nombre con cuidado (existen paquetes con nombres casi iguales a los famosos, publicados para engañar a quien se equivoca al teclear) y mira la página del paquete en PyPI antes de instalarlo: su descripción, su historial de versiones y quién lo mantiene.

### Práctica (en el navegador): Mira un paquete en PyPI antes de instalarlo

No necesitas instalar nada: usa la página pública de pytest.

1. Abre [pypi.org/project/pytest](https://pypi.org/project/pytest/) y busca el comando de instalación que aparece al principio.
2. Lee la versión más reciente y, en «Release history» (historial de versiones), busca la `9.2.0`, la que usa el proyecto.
3. Busca la versión de Python que pide el paquete (`Requires: Python`), en el recuadro «Meta».
4. Abre «Download files» y mira los nombres de los archivos de la versión que estás viendo.

**Qué observar:** la página muestra el comando `pip install pytest`, que instala la versión más reciente. En diciembre de 2026 esa es la 9.2.0, la que fija el proyecto; con el tiempo saldrán otras, y la 9.2.0 seguirá en el historial. El requisito de Python es `>=3.10`, menor que el del curso, así que el proyecto cumple. En «Download files» aparecen dos archivos de esa versión: `pytest-9.2.0-py3-none-any.whl`, el wheel que `pip` descarga, y `pytest-9.2.0.tar.gz`, el código fuente.

En algunos sistemas Linux (y con el Python de Homebrew) `pip` se niega a instalar fuera de un entorno virtual: el sistema marca ese Python como «administrado desde afuera» y `pip` responde con un error `externally-managed-environment`. Es una protección, no un fallo: el estándar que la define es la **PEP 668** (*Python Enhancement Proposal*, propuesta de mejora de Python), y la salida que propone es la que viene en las secciones siguientes, el entorno virtual.

## El problema: dos proyectos que piden versiones distintas del mismo paquete

Con un solo proyecto, instalar en el Python del computador funciona. El problema aparece con el segundo.

> **Imagínalo así.** Una alacena compartida por dos cocineros. Uno hace una receta que pide azúcar morena y el otro, una que pide azúcar blanca, y la alacena solo tiene un estante para «azúcar». Cada vez que uno repone su azúcar, saca la del otro. Ninguno se da cuenta hasta que la receta le sale mal.

Con Python pasa lo mismo. El Python del computador tiene **una sola** carpeta `site-packages`, y en ella solo cabe una versión de cada paquete. Supón que tienes `proyecto-a`, escrito cuando pytest iba en 8.4.2, y `proyecto-b`, nuevo, que usa la 9.2.0. Instalas la 8.4.2 para el primero. Un mes después instalas la 9.2.0 para el segundo, y `pip` hace esto:

```
Attempting uninstall: pytest
  Found existing installation: pytest 8.4.2
  Uninstalling pytest-8.4.2:
    Successfully uninstalled pytest-8.4.2
Successfully installed pytest-9.2.0
```

Esa es la salida real de `pip` al cambiar de versión. Lo que hizo fue **desinstalar** la 8.4.2 para poner la 9.2.0. `proyecto-a`, que no tocaste, perdió la versión que necesitaba. Nada avisó, y lo más probable es que siga funcionando hasta el día en que un cambio entre versiones lo rompa, lejos de la causa y sin mensaje que lo explique. Peor: cuando el problema son versiones de Python distintas o paquetes del sistema operativo que dependen del Python global, un `pip install` en el lugar equivocado puede dañar herramientas del propio sistema, y de ahí viene la protección de la sección anterior.

*Diagrama: **Dos proyectos, un solo lugar donde instalar.** A la izquierda, `proyecto-a` (necesita `pytest==8.4.2`) y `proyecto-b` (necesita `pytest==9.2.0`). Los dos usan el Python del computador, a la derecha, que tiene una sola carpeta `site-packages`. Ahí solo cabe una versión de pytest: la 9.2.0, porque el último `pip install` desinstaló la 8.4.2. `proyecto-a` ya no tiene lo que necesita, y nada avisa hasta que algo falla.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html#08-diagrama-2))

## Entornos virtuales con `venv`: crear, activar y desactivar

La solución es que cada proyecto tenga su propia alacena.

> **Imagínalo así.** Cada proyecto tiene su banco de trabajo, con sus propias herramientas, dentro del mismo taller. El taller (el intérprete de Python) es uno solo y se comparte; los bancos no. Lo que pones en un banco no aparece en el otro, y si un banco queda hecho un desastre, lo desarmas y armas otro sin que el taller se entere.

Un **entorno virtual** (*virtual environment*) es una carpeta que contiene una copia mínima de la configuración de Python y su propia `site-packages`. Python trae el módulo que lo crea, `venv` (la PEP 405 lo describe). Se crea una vez por proyecto, en la carpeta del proyecto y con el nombre `.venv`, que es la costumbre:

```
# Windows
py -m venv .venv

# macOS y Linux
python3 -m venv .venv
```

Esto tarda unos segundos y no imprime nada. Mira lo que apareció:

```
.venv/
├─ pyvenv.cfg          home = C:\Python312 · include-system-site-packages = false · version = 3.12.2
├─ Scripts/            (en macOS y Linux: bin/)  python, pip, activate…
└─ Lib/site-packages/  (en macOS y Linux: lib/python3.12/site-packages/)  vacía, salvo pip
```

`pyvenv.cfg` es la clave: la línea `home` apunta al Python instalado, y el entorno lo usa sin copiarlo. Lo propio del entorno es `site-packages`, que empieza casi vacía (solo trae `pip`). Cada proyecto con su `.venv` tiene entonces su propia versión de cada paquete, y por eso el entorno es **desechable**: no se copia, no se mueve y no se sube al repositorio; si se daña, se borra la carpeta y se vuelve a crear (en la sección siguiente se ve cómo reinstalar todo).

*Diagrama: **Un entorno virtual por proyecto.** Arriba, el Python instalado en el computador, uno solo. Debajo, dos carpetas de proyecto. `proyecto-a/.venv/` tiene su `pyvenv.cfg` (que apunta al Python base), su `python` y su `site-packages` con `pytest 8.4.2`. `proyecto-b/.venv/` tiene la suya con `pytest 9.2.0`. Cada programa usa el `python` de su `.venv` y ve solo lo que hay en esa carpeta: comparten el Python, no los paquetes.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html#08-diagrama-3))

Falta decirle a la terminal que use ese Python. Eso es **activar** (*activate*) el entorno, y el comando depende del sistema y de la terminal:

```
# Windows (PowerShell)
# Windows (cmd)
.venv\Scripts\Activate.ps1
.venv\Scripts\activate.bat

# macOS y Linux
source .venv/bin/activate
```

Al activarlo, el indicador de la terminal cambia y empieza con `(.venv)`. Lo que hace el script, según la documentación, es poner la carpeta `Scripts` (o `bin`) del entorno al principio del `PATH`, la lista de carpetas donde la terminal busca los programas: a partir de ese momento, escribir `python` o `pip` usa los del entorno, en cualquier sistema. Por eso desde aquí los comandos dicen `python` a secas. Para comprobar que estás dentro, el programa `01_donde_estoy.py` pregunta a Python si `sys.prefix` (dónde está el entorno actual) es distinto de `sys.base_prefix` (dónde está el Python instalado). Estas son sus salidas, primero con el entorno activo y después en una terminal sin activar (en Windows, Python 3.12):

```
Python 3.12.2
¿dentro de un entorno virtual? sí
carpeta del entorno: .venv
el intérprete es: Scripts/python.exe
```

```
Python 3.12.2
¿dentro de un entorno virtual? no
carpeta del entorno: Python312
el intérprete es: Python312/python.exe
```

Cuando terminas, el comando `deactivate` (igual en todos los sistemas) deshace el cambio y la terminal vuelve a usar el Python de antes. Tampoco es obligatorio activar: puedes llamar al Python del entorno por su ruta (`.venv\Scripts\python` o `.venv/bin/python`) y funciona igual.

Dos tropiezos de Windows. Si PowerShell responde que la ejecución de scripts está deshabilitada, es su **política de ejecución** (*execution policy*): permite a tu usuario correr scripts firmados o locales con `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, como describe la [documentación de Microsoft](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_execution_policies); o bien usa `cmd` con `activate.bat`, o llama al `python` del entorno por su ruta. Y si `py` no se reconoce, revisa que el Python install manager esté instalado.

El ciclo completo tiene cinco pasos, que la figura junta con los comandos de cada sistema. Solo el primero se hace una vez por proyecto; otro día empiezas en el paso dos.

*Diagrama: **La vida de un entorno virtual en cinco pasos.** Una tabla con una fila por paso y una columna por sistema. 1, crear (una vez por proyecto): `py -m venv .venv` en Windows, `python3 -m venv .venv` en macOS y Linux. 2, activar (cada vez que abres la terminal): `.venv\Scripts\Activate.ps1` en Windows, `source .venv/bin/activate` en macOS y Linux. 3, instalar con el entorno activo: `python -m pip install -r requirements.txt`, igual en todos. 4, trabajar: `python -m registro total`, igual en todos. 5, desactivar: `deactivate`.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html#08-diagrama-4))

> **Laboratorio interactivo: Dos proyectos, dos entornos: instala versiones distintas de un paquete en cada uno y mira qué ve cada programa**
>
> El laboratorio simula `pip` y `venv`, sin instalar nada de verdad: los mensajes son los que imprime `pip`. Cada proyecto pide su versión de pytest en su lista. Con el interruptor en «Sin entorno virtual», los dos proyectos comparten un solo Python: instala el de `proyecto-a`, instala el de `proyecto-b` y corre `python -m pytest --version` en cada uno. Después cambia a «Un entorno virtual por proyecto» y repite. Mira las cajas de `site-packages` y la lectura de abajo: quién instaló qué, y qué versión encuentra cada programa.
>
> Simula `pip` y `venv` sin instalar nada: los mensajes son los que imprime `pip`. Cada proyecto pide su versión de pytest y la instala en su entorno.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html#08-lab-1

### Práctica (en la terminal): Dos proyectos, dos entornos, dos versiones de pytest

Vas a repetir el laboratorio con pip de verdad. Abre una terminal en una carpeta vacía, fuera de `gastos` (por ejemplo, una carpeta nueva en tu escritorio). Necesitas conexión a Internet; los paquetes quedan dentro de cada `.venv`, no en tu Python.

```
# Windows (PowerShell)
mkdir proyecto-a
mkdir proyecto-b
cd proyecto-a
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install pytest==8.4.2
python -m pytest --version
deactivate
cd ..\proyecto-b
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install pytest==9.2.0
python -m pytest --version
deactivate
cd ..\proyecto-a
.venv\Scripts\python -m pytest --version

# macOS y Linux
mkdir proyecto-a
mkdir proyecto-b
cd proyecto-a
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pytest==8.4.2
python -m pytest --version
deactivate
cd ../proyecto-b
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pytest==9.2.0
python -m pytest --version
deactivate
cd ../proyecto-a
.venv/bin/python -m pytest --version
```

1. Ejecuta los comandos de tu sistema en orden. Mira que el indicador de la terminal cambie a `(.venv)` al activar y vuelva a la normalidad al desactivar.
2. Anota lo que imprime cada `python -m pytest --version`.
3. Al terminar, borra las carpetas `proyecto-a` y `proyecto-b` cuando quieras: no dejaron nada fuera de ellas.

**Qué observar:** el primer `pytest --version` dice `pytest 8.4.2` y el segundo, `pytest 9.2.0`. El último comando, ya fuera del entorno y de vuelta en `proyecto-a`, dice otra vez `pytest 8.4.2`: la instalación de `proyecto-b` no tocó la de `proyecto-a`, porque cada proyecto tiene su carpeta `site-packages`. Al final de cada instalación, `pip` puede avisar de que hay una versión nueva de `pip`; es un aviso, no un error.

## `requirements.txt` y versiones fijas para que el proyecto se instale igual en otra máquina

Los entornos son desechables, y eso exige una forma de reconstruirlos: una lista de qué necesita el proyecto.

> **Imagínalo así.** La lista de compras de una receta, con la marca y el tamaño exactos: «harina de trigo, 1 kg» no es lo mismo que «harina, la que haya». Quien tenga la lista compra lo mismo, en su casa o en la de otro, y la receta sale igual. Sin lista, cada uno improvisa.

Un archivo `requirements.txt` es esa lista: un paquete por línea, con la versión. El del proyecto `gastos` tiene una sola línea:

```
pytest==9.2.0
```

El `==` **fija** la versión (*pin*): exactamente la 9.2.0, no otra. Se puede ser más flexible con operadores como `>=9,<10` («la 9 o más nueva, pero menor que la 10»), pero con la versión fija el proyecto se instala igual en tu computador, en el de un compañero y en un servidor, hoy y dentro de un año. Los números de una versión como `9.2.0` siguen el esquema de **versiones semánticas** (*semantic versioning*): mayor, menor y parche; las convenciones están en el [curso de DevOps](https://aaramirez.github.io/devops/02-git.html). Para instalar todo lo que dice el archivo:

```
python -m pip install -r requirements.txt
```

La opción `-r` (*requirements*) lee el archivo. Hay un detalle que sorprende: el archivo tiene una línea y se instalan seis paquetes, como en la sección de `pip show`. El archivo anota **lo que tú pides** (pytest), y `pip` trae además lo que pytest necesita. La figura lo muestra, y el programa `03_arbol_de_dependencias.py` lo dibuja en tu terminal con lo que tienes instalado.

*Diagrama: **Pediste un paquete, quedaron instalados seis.** A la izquierda, `requirements.txt` con una línea: `pytest==9.2.0`. En el centro, el árbol que `pip` resuelve: pytest 9.2.0 necesita iniconfig 2.3.1, packaging 26.4, pluggy 1.7.0 y pygments 2.21.0, y en Windows también colorama 0.4.6. A la derecha, lo que muestra `pip freeze` al terminar: seis líneas, cada una con su versión exacta.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html#08-diagrama-5))

```
pytest 9.2.0
  colorama 0.4.6
  iniconfig 2.3.1
  packaging 26.4
  pluggy 1.7.0
  pygments 2.21.0
```

Esa es la salida de `python cap08_entornos_virtuales/03_arbol_de_dependencias.py` en Windows. En macOS y Linux no aparece `colorama`: pytest lo pide solo cuando el sistema es Windows, y quedan cinco paquetes. El mismo comando con otro nombre (`python cap08_entornos_virtuales/03_arbol_de_dependencias.py pluggy`) dibuja el árbol de ese paquete.

El comando `python -m pip freeze` (*freeze*, «congelar») muestra todo lo instalado en el entorno, con versión exacta, en el mismo formato de `requirements.txt`:

```
colorama==0.4.6
iniconfig==2.3.1
packaging==26.4
pluggy==1.7.0
Pygments==2.21.0
pytest==9.2.0
```

Hay dos estilos. El **mínimo**, como el del proyecto, escribe solo lo que pides y deja que `pip` resuelva el resto: se lee fácil, pero con el tiempo las dependencias de pytest pueden cambiar de versión. El **congelado** escribe todo, con `python -m pip freeze > congelado.txt`: se instala idéntico siempre, a costa de un archivo largo que nadie escribió a mano. Los proyectos serios suelen guardar los dos: lo que piden y, aparte, el resultado exacto. (`pip list --outdated` dice qué paquetes tienen versiones más nuevas; un proyecto con todo fijado necesita esa revisión de vez en cuando, para no quedarse con versiones con fallos de seguridad.)

> **Laboratorio interactivo: Árbol de dependencias: agrega un paquete y mira qué otros paquetes arrastra**
>
> Elige uno o más paquetes de PyPI (pytest, requests, flask, rich, pandas): son los que pides en tu `requirements.txt`. Al centro se arma el árbol de lo que cada uno necesita, con las versiones que `pip` instaló al medir; a la derecha, lo que queda instalado, como lo mostraría `pip freeze`. Abajo, el recuento: cuántas líneas escribiste y cuántos paquetes llegaron. Combina `pytest` con `rich` y mira cómo se comparte `pygments`. Cambia entre Windows y macOS o Linux y mira qué paquete desaparece.
>
> Versiones medidas el 12 de diciembre de 2026 con `pip` en Python 3.12. Con otra fecha u otro Python pueden cambiar; la forma del árbol, no.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html#08-lab-2

### Práctica (en la terminal): Instala el proyecto desde su `requirements.txt`

Vas a armar el entorno del proyecto `gastos`, instalar sus dependencias y correr las pruebas. Necesitas conexión a Internet y una terminal en la carpeta raíz de `gastos`. El último comando desactiva el entorno.

```
# Windows (PowerShell)
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pip freeze
python -m pytest
python cap08_entornos_virtuales/03_arbol_de_dependencias.py
deactivate

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip freeze
python -m pytest
python cap08_entornos_virtuales/03_arbol_de_dependencias.py
deactivate
```

1. Ejecuta los comandos de tu sistema en orden.
2. Cuenta las líneas que imprime `pip freeze` y compáralas con las del archivo `requirements.txt`.
3. Lee la última línea de `pytest` y los paquetes del árbol.
4. Después de `deactivate`, intenta `python -m pytest` y lee el mensaje (en macOS y Linux, `python3 -m pytest`).

**Qué observar:** la instalación imprime `Successfully installed` con seis paquetes en Windows (cinco en macOS y Linux) y `pip freeze` los lista con sus versiones: una línea pedida, seis instaladas. `pytest` termina con una línea como `N passed in 0.13s`: la `N` cuenta todas las pruebas del proyecto completo y no debe haber ninguna `failed`; el tiempo cambia en cada computador. El árbol de `pytest` coincide con la figura. Tras `deactivate`, el último comando falla con `No module named pytest`, o usa otro pytest si tienes uno instalado fuera: en tu Python global no quedó nada. El entorno quedó en la carpeta `.venv`; no se sube a ningún repositorio.

## `pyproject.toml` y herramientas más nuevas como uv

> **Imagínalo así.** Si `requirements.txt` es la lista de compras, `pyproject.toml` es la ficha técnica del proyecto: su nombre, su versión, qué Python necesita y qué paquetes usa, cada cosa en su lugar. La lista de compras sirve para ir al almacén; la ficha sirve para describir el proyecto completo a cualquier herramienta que lo lea.

`pyproject.toml` es un archivo en formato **TOML** (*Tom's Obvious, Minimal Language*, un formato de configuración fácil de leer) que fijan varios estándares de Python: la PEP 518 define cómo se declara con qué se construye un proyecto, la PEP 621 define la tabla `[project]` con el nombre, la versión y las dependencias, y la PEP 735 define los **grupos de dependencias** (*dependency groups*), como uno para desarrollo. Así se vería el del registro de gastos (está en `cap08_entornos_virtuales/ejemplo_pyproject/pyproject.toml`):

```
[project]
name = "gastos"
version = "0.1.0"
description = "El registro de gastos personales del curso Programación en Python"
requires-python = ">=3.11"
dependencies = []

[dependency-groups]
dev = ["pytest==9.2.0"]
```

El registro no depende de ningún paquete de terceros (`dependencies = []`); pytest solo se necesita para desarrollar, y por eso va en el grupo `dev`. Con `pip` se instala con `python -m pip install --group dev` (desde `pip` 25.1). Este archivo es el que leen las herramientas modernas, y la más conocida hoy es **uv**: un administrador de paquetes y proyectos escrito en Rust, muy rápido, que hace el trabajo de `venv`, `pip` y varias herramientas más con una sola. Se instala con `pip`, dentro de un entorno virtual como todo lo de este capítulo, o con el instalador que documenta su sitio:

```
python -m pip install uv
```

Con él, los mismos pasos se escriben así (los comandos son de la documentación de uv, y esta guía los corrió con la versión 0.13.15):

| Tarea | `venv` y `pip` | uv |
|---|---|---|
| Crear el entorno | `python -m venv .venv` | `uv venv` |
| Instalar de `requirements.txt` | `python -m pip install -r requirements.txt` | `uv pip install -r requirements.txt` |
| Instalar según `pyproject.toml` | `python -m pip install --group dev` | `uv sync` |
| Agregar una dependencia | escribir la línea en el archivo y `pip install` | `uv add pytest==9.2.0` |
| Correr un programa en el entorno | activar y `python programa.py` | `uv run pytest` |

`uv add` edita por ti la lista de dependencias de `pyproject.toml`, y `uv sync` crea el entorno `.venv` si no existe, instala lo que dice el archivo y escribe un archivo `uv.lock`, que guarda la versión exacta de cada paquete, incluidos los que pytest arrastra, igual que un `freeze` pero válido para todos los sistemas. `uv run` ejecuta un programa dentro del entorno sin activarlo. Hay más herramientas con el mismo objetivo (Poetry, Hatch y, para ciencia de datos, conda), y todas leen o escriben un `pyproject.toml`. Cambian rápido: si un comando de uv no responde como aquí, manda [su documentación](https://docs.astral.sh/uv/).

Este curso usa `venv`, `pip` y `requirements.txt`. Vienen con Python, sirven en cualquier computador y lo que se aprende con ellos (el entorno, la versión fijada, el árbol de dependencias) se traduce tal cual a uv, a Poetry y al resto. Elegir otra herramienta más adelante es cambiar de comandos, no de ideas.

### En otros lenguajes

En JavaScript, `npm` resuelve el mismo problema con otro reparto. Las dependencias se anotan en `package.json`, la lista exacta de lo instalado en `package-lock.json`, y por omisión `npm install` pone los paquetes dentro de una carpeta `node_modules` del propio proyecto: ya hay un aislamiento por proyecto, sin pedir nada. La comparación completa está en el [capítulo de npm](https://aaramirez.github.io/javascript/09-npm.html) del curso de JavaScript. En Python el aislamiento hay que crearlo (con `venv`), pero el resultado es el mismo: cada proyecto con sus versiones.

## La terminal a fondo está en Línea de comandos y PowerShell

Este capítulo usó la terminal con soltura: entrar a una carpeta con `cd`, listar, activar un entorno, correr programas. Si algo de eso te costó, el curso [Línea de comandos y PowerShell](https://aaramirez.github.io/linea-de-comandos/) lo explica desde cero: qué es una terminal en [su primer capítulo](https://aaramirez.github.io/linea-de-comandos/01-que-es-la-terminal.html), cómo moverse por las carpetas en [el segundo](https://aaramirez.github.io/linea-de-comandos/02-moverse-por-las-carpetas.html) y qué es el `PATH` y por qué activar un entorno lo cambia en [«Entorno y programas»](https://aaramirez.github.io/linea-de-comandos/10-entorno-y-programas.html). Con el entorno virtual listo, el siguiente capítulo, [archivos](https://aaramirez.github.io/programacion-python/09-archivos.html), enseña a guardar los gastos para que sobrevivan al cierre del programa.

> **En la práctica.** **Qué va al repositorio y qué no.** En un equipo de software, el proyecto se guarda en un repositorio, y la regla de las dependencias es siempre la misma. Va el archivo que dice qué se necesita (`requirements.txt` o `pyproject.toml`, y el archivo de versiones exactas si lo hay). **No** va la carpeta `.venv`: pesa mucho, no es portable (sus programas guardan rutas absolutas de tu computador) y se reconstruye en segundos. Quien se une al proyecto clona el repositorio, crea su entorno e instala desde el archivo. Y el servidor de **integración continua** (*continuous integration*, que corre las pruebas con cada cambio) hace exactamente lo mismo, en una máquina limpia: por eso una dependencia que solo existe en tu computador, pero no está en el archivo, hace que tus pruebas pasen en tu equipo y fallen en el servidor. La integración continua está en el [curso de DevOps](https://aaramirez.github.io/devops/03-integracion-continua.html).

## Lo que te llevas

**Las dependencias de cada proyecto, aisladas y escritas.** Python se instala una vez en el computador, y los paquetes de terceros se traen de PyPI con `python -m pip install`. Si todos los proyectos instalan en el mismo Python, el último `pip install` gana y los demás se rompen sin aviso. El **entorno virtual** da a cada proyecto su propia carpeta `site-packages`: se crea con `python -m venv .venv`, se activa para que `python` y `pip` sean los suyos, y se desactiva con `deactivate`. Como el entorno se puede borrar y volver a crear, lo que el proyecto necesita se escribe en un archivo: `requirements.txt` con las versiones fijas (`==`), o `pyproject.toml` si usas uv u otra herramienta moderna. Lo que pides es corto y lo que se instala es largo, porque cada paquete arrastra sus dependencias, y `pip freeze` muestra todo. Y la carpeta `.venv` nunca va al repositorio: lo que va es el archivo que permite reconstruirla.

## Pruébate

### Pruébate

- **¿Por qué se escribe `python -m pip install …` y no solo `pip install …`?**
  Respuesta: Porque así se usa el `pip` que pertenece al mismo Python con el que correrás tus programas. Con varios Pythons instalados, un `pip` suelto puede instalar el paquete en otro y el `import` fallaría.
- **Instalas pytest 8.4.2 para un proyecto y después pytest 9.2.0 para otro, ambos en el Python del computador. ¿Qué pasa con el primero?**
  Respuesta: `pip` desinstala la 8.4.2 al instalar la 9.2.0, porque `site-packages` guarda una sola versión de cada paquete. El primer proyecto pasa a usar la 9.2.0 sin aviso.
- **¿Qué contiene una carpeta `.venv` y qué no contiene?**
  Respuesta: Contiene `pyvenv.cfg` (que apunta al Python instalado), los programas `python` y `pip` del entorno y su propia `site-packages`. No contiene una copia del intérprete ni de la biblioteca estándar: usa los del Python instalado.
- **¿Para qué sirve activar el entorno, y es obligatorio?**
  Respuesta: Activar pone la carpeta del entorno al principio del `PATH`, y así `python` y `pip` son los del entorno. No es obligatorio: llamar al `python` del entorno por su ruta, como `.venv/bin/python`, da el mismo resultado.
- **El `requirements.txt` del proyecto tiene una línea y se instalan seis paquetes. ¿Cómo se explica?**
  Respuesta: El archivo anota lo que tú pides (`pytest==9.2.0`). `pip` instala además las dependencias de pytest y las de ellas: colorama (en Windows), iniconfig, packaging, pluggy y pygments. `pip freeze` muestra todo lo instalado.
- **¿Por qué la carpeta `.venv` no se sube al repositorio, y qué se sube en su lugar?**
  Respuesta: Porque es pesada, no es portable (guarda rutas absolutas de tu computador) y se puede reconstruir. Se sube el archivo con las dependencias (`requirements.txt` o `pyproject.toml`), con el que cualquiera crea su propio entorno.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Un `.whl` es en realidad un archivo zip. ¿Qué trae dentro (por ejemplo la carpeta `.dist-info`) y qué significan las partes del nombre `pytest-9.2.0-py3-none-any.whl`?
   Pista: busca «Python wheel file name convention» en packaging.python.org.
2. ¿Qué significan los símbolos `~=`, `>=` y `!=` en un `requirements.txt`, y cuándo conviene una versión fija en lugar de un rango?
   Pista: busca «version specifiers» en packaging.python.org.
3. ¿Cómo sabe `pip` qué versión de cada dependencia instalar cuando dos paquetes piden versiones distintas de un tercero?
   Pista: busca «pip dependency resolver» y «resolución de dependencias».
4. ¿Qué es `pip-tools` (el comando `pip-compile`) y en qué se diferencia de `pip freeze` para fijar versiones?
   Pista: busca «pip-tools pip-compile».
5. ¿Qué diferencia hay entre `pip`, `pipx` y `conda`, y cuándo se usa cada uno?
   Pista: busca «pipx install» y «conda frente a pip».
6. ¿Qué es la capa de «Python de usuario» y por qué `pip install --user` ya no basta en muchos sistemas?
   Pista: busca «pip install --user» y «PEP 668».

## Para saber más

### Para saber más

- [Entornos virtuales y paquetes (tutorial oficial)](https://docs.python.org/es/3/tutorial/venv.html) · cómo crear, activar y usar entornos con venv y pip, en español
- [El módulo venv](https://docs.python.org/es/3/library/venv.html) · la referencia completa, con la tabla de activación de cada terminal, en español
- [Instalar paquetes con pip y entornos virtuales](https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/) · la guía de la comunidad de empaquetado, en inglés
- [Formato de requirements.txt](https://pip.pypa.io/en/stable/reference/requirements-file-format/) · todo lo que cabe en el archivo, en inglés
- [Cómo escribir un pyproject.toml](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/) · las tablas [project] y [dependency-groups], en inglés
- [Documentación de uv](https://docs.astral.sh/uv/) · instalación, proyectos y la interfaz compatible con pip, en inglés
- [PyPI](https://pypi.org/) · el índice de paquetes, con buscador, historial de versiones y descripción de cada proyecto, en inglés

---

# Leer y guardar archivos

*Hasta aquí tus gastos viven en la memoria del programa: cierras la terminal y desaparecen. En este capítulo el registro aprende a guardarlos y a recuperarlos. Vas a encontrar archivos con rutas que no se rompen cuando cambias de sistema operativo, a abrirlos con with para que se cierren solos, a entender por qué una tilde puede salir convertida en dos símbolos raros, y a guardar los 12 gastos en dos formatos de texto, CSV (*comma-separated values*, valores separados por comas) y JSON (*JavaScript Object Notation*, notación de objetos de JavaScript), que cualquier otro programa puede leer.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-python/09-archivos.html.

## Rutas: absolutas, relativas y `pathlib`

Un programa que no guarda nada olvida todo al terminar. El registro de gastos necesita un lugar donde dejar sus 12 gastos entre una ejecución y otra, y ese lugar es un **archivo** (*file*): un contenido con nombre que vive en una carpeta del disco. Para pedirle a Python que abra uno, primero hay que decirle dónde está.

> **Imagínalo así.** Una dirección se puede dar de dos maneras. La completa dice país, ciudad, calle y número: sirve desde cualquier lugar del mundo. La corta dice «dos cuadras al norte y la puerta azul»: solo sirve si sabes desde dónde se cuenta. Las rutas de los archivos funcionan igual. La completa nunca se confunde; la corta es más cómoda, pero depende del punto de partida.

La **ruta** (*path*) es esa dirección: la lista de carpetas que hay que cruzar hasta el archivo. La **ruta absoluta** (*absolute path*) empieza en la raíz del disco y funciona desde cualquier parte: `C:\Users\tu-usuario\gastos\datos\gastos.csv` en Windows, `/Users/tu-usuario/gastos/datos/gastos.csv` en macOS, `/home/tu-usuario/gastos/datos/gastos.csv` en Linux. La **ruta relativa** (*relative path*) empieza en el **directorio actual** (*current working directory*), la carpeta desde la que corriste el programa: `datos/gastos.csv`.

Ahí está la trampa de las rutas relativas: cuentan desde donde **corres** el programa, no desde donde el programa **está guardado**. Si corres `python cap09_archivos/02_leer_texto.py` desde la carpeta `gastos`, `datos/gastos.csv` existe. Si entras primero a `cap09_archivos` y corres `python 02_leer_texto.py`, Python busca `cap09_archivos/datos/gastos.csv`, que no existe. Por eso los programas de este curso se corren siempre desde la raíz del proyecto. Cómo moverte entre carpetas en la terminal está en [Línea de comandos y PowerShell](https://aaramirez.github.io/linea-de-comandos/02-moverse-por-las-carpetas.html), y cómo organiza un sistema operativo sus carpetas, en [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/11-sistemas-de-archivos.html).

*Diagrama: **Una ruta, dos maneras de decirla.** A la izquierda, el árbol de carpetas del proyecto: `gastos` con `datos`, que contiene `gastos.csv`, y `cap09_archivos`, que contiene los programas del capítulo. La carpeta `gastos` está marcada como «directorio actual: desde aquí se corrió el programa». Una línea naranja baja por `datos` hasta `gastos.csv`: es la ruta relativa `datos/gastos.csv`. Una línea azul empieza en la raíz del disco y recorre todas las carpetas: es la ruta absoluta. A la derecha, la ruta dividida en sus partes con las propiedades de `pathlib`: `parent` es `datos`, `name` es `gastos.csv`, `stem` es `gastos` y `suffix` es `.csv`.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/09-archivos.html#09-diagrama-1))

Escribir rutas como texto pegado (`"datos" + "/" + "gastos.csv"`) tiene un problema: Windows separa las carpetas con `\` y macOS y Linux con `/`. El módulo `pathlib` de la biblioteca estándar resuelve eso. Un **`Path`** (*ruta*) es un objeto que representa una ruta y sabe cómo se escribe en tu sistema. Las carpetas se unen con el operador `/`, y el objeto ofrece propiedades para sus partes y preguntas sobre el disco. Este es el núcleo de `01_rutas.py`:

```
from pathlib import Path

ruta = Path("datos") / "gastos.csv"   # relativa: se cuenta desde donde corres el programa

print("nombre:", ruta.name)
print("sin extensión:", ruta.stem)
print("extensión:", ruta.suffix)
print("carpeta:", ruta.parent)
print("existe:", ruta.exists())
print("es absoluta:", ruta.is_absolute())

absoluta = ruta.resolve()             # la misma ruta, completa desde la raíz del disco
print("es absoluta:", absoluta.is_absolute())
print("cambiar extensión:", ruta.with_suffix(".json"))
```

```
nombre: gastos.csv
sin extensión: gastos
extensión: .csv
carpeta: datos
existe: True
es absoluta: False
es absoluta: True
cambiar extensión: datos\gastos.json
```

(La última línea sale con `\` en Windows y con `datos/gastos.json` en macOS y Linux: `pathlib` escribe la ruta como la escribe tu sistema.) Fíjate en que `with_suffix` no cambia ningún archivo del disco: solo calcula una ruta nueva. Y que `Path("datos") / "gastos.csv"` tampoco crea nada: un `Path` es una dirección, no el archivo. Puede apuntar a algo que no existe todavía, y para eso está `exists()`.

Dos recursos más de `pathlib` que vas a usar enseguida: `ruta.mkdir(parents=True, exist_ok=True)`, que crea una carpeta (y las que falten) sin quejarse si ya existe, y `Path.cwd()`, que dice cuál es el directorio actual. Y si algún día necesitas que el programa encuentre sus datos esté donde esté la terminal, `Path(__file__).parent` es la carpeta donde está guardado el programa, sin importar desde dónde lo corres.

### Práctica (en la terminal): La misma ruta relativa, desde dos carpetas

Vas a correr `01_rutas.py` desde la raíz del proyecto y después desde dentro de `cap09_archivos`, y ver cómo una ruta relativa cambia de significado. Abre una terminal en la carpeta `gastos`, con el entorno virtual activo (capítulo 8).

```
python cap09_archivos/01_rutas.py
cd cap09_archivos
python 01_rutas.py
cd ..
```

1. Corre el primero y mira la línea `existe`.
2. Entra a `cap09_archivos`, corre el programa otra vez y compara `existe` y la línea que muestra el final de la ruta absoluta.
3. Vuelve a la raíz con `cd ..`.

**Qué observar:** la primera vez `existe: True`; la segunda, `existe: False`, aunque el programa y el archivo son los mismos. Ahora `datos/gastos.csv` se busca dentro de `cap09_archivos`, y la ruta absoluta lo muestra: termina en `cap09_archivos\datos\gastos.csv` (con `/` en macOS y Linux). Una ruta relativa depende de la carpeta donde estás, y la absoluta dice exactamente dónde busca.

## Abrir, leer y escribir con `open` y `with`

Con la ruta en la mano, falta abrir el archivo. La función `open` lo abre y devuelve un **objeto archivo** (*file object*): el objeto con el que se lee y se escribe.

> **Imagínalo así.** Un archivo es un cuaderno guardado en un estante. Para usarlo lo sacas (abrir), lees o escribes y lo devuelves (cerrar). Si lo dejas abierto sobre la mesa se puede perder una hoja, ensuciar o quedar tomado cuando otro lo necesita. Con `with` es como pedirlo prestado en una biblioteca: el préstamo dura mientras estás en la sala de lectura y se devuelve solo al salir, aunque salgas corriendo.

Python no escribe en el disco cada vez que llamas a `write`: junta lo escrito en una memoria intermedia (un **búfer**, *buffer*) y lo manda al disco al cerrar. Cerrar el archivo no es una cortesía: es lo que garantiza que todo quedó guardado y que el sistema operativo libera el archivo. La forma de no olvidarlo es la sentencia `with`:

```
with open("datos/gastos.csv", encoding="utf-8") as f:
    primera = f.readline()
    resto = f.read()
print(f.closed)    # True: al salir del bloque, el archivo se cerró solo
```

`open(ruta, modo, encoding=...)` recibe tres cosas: la ruta (un texto o un `Path`), el **modo** (*mode*), que dice qué se va a hacer, y la codificación, de la que hablamos en la sección siguiente. El modo por defecto es `"r"`, leer. Los que vas a usar:

| Modo | Qué hace | Si el archivo no existe | Si ya existe |
|---|---|---|---|
| `"r"` | Lee | Error | Lo lee desde el principio |
| `"w"` | Escribe | Lo crea | **Lo vacía** y escribe desde cero |
| `"a"` | Agrega (*append*) | Lo crea | Escribe al final, sin tocar lo que había |
| `"x"` | Crea y escribe | Lo crea | Error: no pisa un archivo existente |
| `"r+"` | Lee y escribe | Error | Lee y escribe desde el principio, sin vaciarlo |

(Agregar una `b` al modo, como en `"rb"`, abre el archivo como bytes crudos en lugar de texto, para imágenes o archivos comprimidos. Los gastos son texto, y no la necesitas.) La fila que hay que respetar es la de `"w"`: abrir un archivo existente para escribir **borra su contenido al instante**, antes de que escribas una sola línea. Para agregar un gasto sin perder los anteriores, el modo es `"a"`.

*Diagrama: **Qué le pasa al archivo con cada modo.** Una tabla con una fila por modo (`r`, `w`, `a`, `x`, `r+`) y tres columnas: el archivo antes de abrir, qué hace el programa y el archivo después. El archivo de ejemplo es `notas.txt` con dos líneas: «Pagar la luz» y «Comprar pan». Con `r` no cambia. Con `w` queda vacío y con lo nuevo. Con `a` conserva las dos líneas y suma una abajo. Con `x` falla si el archivo ya existe y no toca nada. Con `r+` conserva todo y lo nuevo pisa desde el principio. Las filas que destruyen o pueden destruir datos (`w` y `r+`) van con el borde naranja; la que agrega sin riesgo (`a`) va en verde.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/09-archivos.html#09-diagrama-2))

> **Laboratorio interactivo: Modos de apertura: elige `r`, `w`, `a`, `x` o `r+`, y mira qué le pasa al archivo**
>
> El laboratorio arma un programa de dos líneas con el modo y la acción que elijas y lo corre con Python de verdad dentro de la página. Tiene un archivo `notas.txt` con dos líneas, que puedes borrar con la casilla. Verás el archivo antes y después, el programa, lo que imprimió y el error si lo hubo: probar `"r"` para escribir, `"x"` sobre un archivo que ya existe o `"r"` sobre uno que borraste es la mejor manera de ver cada mensaje.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/09-archivos.html#09-lab-1

Con esto se escriben los dos primeros programas. `02_leer_texto.py` lee `datos/gastos.csv` de tres maneras: una línea con `readline()`, todo el resto con `read()` y, la más usada, recorriendo el archivo con un `for`, que entrega una línea por vuelta:

```
with open("datos/gastos.csv", encoding="utf-8") as f:
    for numero, linea in enumerate(f, start=1):
        if numero > 3:
            break
        print(numero, linea.rstrip("\n"))
```

```
1 fecha,descripcion,categoria,monto
2 2026-11-03,Mercado,comida,42.30
3 2026-11-05,Pase de bus del mes,transporte,25.00
```

Cada línea llega con su salto de línea (`"\n"`) al final, y por eso el `rstrip("\n")`: sin él, `print` agregaría su propio salto y verías una línea en blanco entre cada gasto. Para guardar, `03_escribir_y_agregar.py` escribe tres notas y deja el archivo así:

```
with open(notas, "w", encoding="utf-8") as f:   # "w": crea el archivo o lo vacía
    f.write("Pagar la luz\n")
    f.write("Comprar pan\n")

with open(notas, "a", encoding="utf-8") as f:   # "a": agrega al final
    f.write("Llamar al banco\n")
```

`write` escribe exactamente lo que le das: no agrega saltos de línea por su cuenta, y por eso cada texto lleva su `"\n"`. La salida del programa, que vuelve a leer el archivo después de cada paso:

```
después de «w»: ['Pagar la luz', 'Comprar pan']
después de «a»: ['Pagar la luz', 'Comprar pan', 'Llamar al banco']
después de «w» otra vez: ['Solo esta nota']
```

Para lo más sencillo, `pathlib` trae atajos que abren, leen o escriben y cierran en una sola llamada: `ruta.read_text(encoding="utf-8")` devuelve todo el contenido y `ruta.write_text(texto, encoding="utf-8")` lo reemplaza. Sirven para archivos pequeños; para recorrer uno grande, el `with` y el `for`.

¿Y si la ruta tiene un error? Mira `10_archivo_que_no_existe.py`, que pide `datos/gastoss.csv`, con una `s` de más:

```
Traceback (most recent call last):
  File "…\cap09_archivos\10_archivo_que_no_existe.py", line 2, in <module>
    with open("datos/gastoss.csv", encoding="utf-8") as f:
         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
FileNotFoundError: [Errno 2] No such file or directory: 'datos/gastoss.csv'
```

Un archivo que falta, o que no se puede abrir, es el error más común al trabajar con archivos, y es una **excepción** (*exception*): un aviso que detiene el programa. Cómo atraparla para que el registro arranque vacío en lugar de caerse, el tema del [capítulo 10](https://aaramirez.github.io/programacion-python/10-excepciones.html). Qué hace `with` por debajo (y qué pasa si el programa falla a la mitad) se explica ahí mismo, en la sección de los administradores de contexto.

*Diagrama: **Qué pasa dentro de un `with open(...)`.** Un diagrama de flujo de arriba hacia abajo. Primero, `open(ruta, "w")` abre el archivo y entrega el objeto `f`. Después, el cuerpo del bloque: `f.write(...)`, que deja el texto en el búfer. Al llegar al final del bloque, se cierra el archivo (el búfer se vacía en el disco y el sistema libera el archivo). Una segunda flecha, naranja, sale del cuerpo del bloque con la etiqueta «si algo falla a la mitad» y llega a la misma caja de cerrar: el archivo se cierra de todas formas. Al costado, el programa sin `with`: si se olvida `f.close()`, lo escrito puede quedarse en el búfer.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/09-archivos.html#09-diagrama-3))

### Práctica (en la terminal): Los modos `w`, `a` y `x` sobre un archivo real

Vas a correr `03_escribir_y_agregar.py`, mirar el archivo que deja y después cambiarle el modo para ver el error de `"x"`. Abre una terminal en la carpeta `gastos`, con el entorno virtual activo.

```
python cap09_archivos/03_escribir_y_agregar.py
```

```
# Windows
type cap09_archivos\salida\notas.txt

# macOS y Linux
cat cap09_archivos/salida/notas.txt
```

1. Corre el programa y mira sus tres líneas de salida. Después muestra el archivo con el comando de tu sistema.
2. Abre `03_escribir_y_agregar.py` en tu editor y cambia el primer `"w"` por `"x"`, guarda y vuelve a correrlo.
3. Devuelve el `"x"` a `"w"` y corre una vez más para dejarlo como estaba.

**Qué observar:** el archivo termina con una sola línea, `Solo esta nota`: la segunda apertura con `"w"` borró las tres anteriores. Con `"x"` el programa se detiene en la primera apertura con `FileExistsError: [Errno 17] File exists`, porque `notas.txt` ya existía de la primera corrida: `"x"` se negó a pisarlo. Es el modo para cuando perder un archivo existente sería un error.

## Codificación: por qué UTF-8 y qué pasa con las tildes

Hasta ahora escribimos «texto» sin preguntar cómo se guarda un texto. Un disco no guarda letras: guarda **bytes** (*bytes*), números del 0 al 255. Para guardar «Café» hay que decidir qué número representa cada letra, y esa tabla de equivalencias es la **codificación** (*encoding*).

> **Imagínalo así.** Piensa en el código Morse. El mismo mensaje se puede transmitir con puntos y rayas, y quien lo recibe necesita el mismo cuaderno de equivalencias para leerlo. Si lo lee con otro cuaderno, no recibe un error: recibe letras equivocadas. Con los archivos de texto pasa lo mismo: el archivo no dice con qué «cuaderno» se escribió, y quien lo lee tiene que adivinarlo o que se lo digan.

Hubo muchos cuadernos. **ASCII** (*American Standard Code for Information Interchange*, código estándar estadounidense para el intercambio de información, de la década de 1960) usa un byte por carácter pero solo tiene 128 y no trae la «é», ni tildes, ni «ñ». **Latin-1** (`latin-1`, el estándar **ISO 8859-1**, de la *International Organization for Standardization*, Organización Internacional de Normalización) añade las letras de Europa occidental: la «é» es el byte 233 (en **hexadecimal**, que cuenta de 16 en 16 con los dígitos 0-9 y A-F, es `E9`). **Windows-1252** (`cp1252`) es la variante que usó Windows durante décadas: coincide con latin-1 en la «é», pero usa los bytes 0x80 a 0x9F para símbolos como el euro «€». Ninguna alcanza para escribir en chino o en árabe. **Unicode** resolvió eso con un número único para cada carácter de cualquier idioma, y **UTF-8** (*Unicode Transformation Format*, formato de transformación de Unicode, de 8 bits) es la manera de guardar esos números como bytes: usa de uno a cuatro bytes por carácter, los caracteres de ASCII siguen ocupando un solo byte (por eso un archivo ASCII ya es UTF-8 válido) y las demás letras ocupan más. Es la codificación de casi toda la web y la que usa este curso.

`04_codificacion.py` lo muestra con la palabra «Café»:

```
texto = "Café"
utf8 = texto.encode("utf-8")
latin1 = texto.encode("latin-1")
print("UTF-8:  ", list(utf8), "->", len(utf8), "bytes")
print("latin-1:", list(latin1), "->", len(latin1), "bytes")
print("leer UTF-8 como UTF-8:   ", utf8.decode("utf-8"))
print("leer UTF-8 como latin-1: ", utf8.decode("latin-1"))
print("leer latin-1 como cp1252:", latin1.decode("cp1252"))
```

```
UTF-8:   [67, 97, 102, 195, 169] -> 5 bytes
latin-1: [67, 97, 102, 233] -> 4 bytes
leer UTF-8 como UTF-8:    Café
leer UTF-8 como latin-1:  CafÃ©
leer latin-1 como cp1252: Café
```

`encode` convierte un `str` en bytes con la codificación que le digas, y `decode` hace el camino inverso. Las tres primeras letras son iguales en las dos codificaciones. La «é» es la que cambia: dos bytes (195 y 169) en UTF-8, uno solo (233) en latin-1. Y la tercera línea es el error clásico: los dos bytes de la «é» de UTF-8 leídos con el cuaderno de latin-1 se convierten en dos caracteres, `Ã` y `©`. Si alguna vez ves «CafÃ©» en una hoja de cálculo o en una página web, es exactamente esto: un texto guardado en UTF-8 y leído como si fuera otra codificación.

*Diagrama: **El mismo texto, dos juegos de bytes.** Arriba, la palabra «Café» con sus cuatro letras. Debajo, dos filas de cajas con los bytes en hexadecimal. UTF-8: `43 61 66 C3 A9`, con la «é» en dos cajas unidas, resaltadas. Latin-1: `43 61 66 E9`, con la «é» en una sola caja. Una flecha naranja lleva los dos bytes de UTF-8 `C3 A9` hacia una tabla de latin-1, donde `C3` es `Ã` y `A9` es `©`, y el resultado, «CafÃ©», aparece abajo con el rótulo «leído con el cuaderno equivocado». Una segunda flecha, verde, lleva los mismos bytes a UTF-8 y devuelve «Café». Debajo, el consejo: «escribe y lee siempre con `encoding="utf-8"`».* ([ver el diagrama](https://aaramirez.github.io/programacion-python/09-archivos.html#09-diagrama-4))

¿Y `open`, qué codificación usa si no le dices nada? Hasta Python 3.14, la que tenga configurada tu sistema, y en Windows no era UTF-8 por defecto. El mismo programa podía leer bien en una computadora y mal en otra. Desde Python 3.15 (octubre de 2026), `open` usa UTF-8 por defecto ([PEP 686](https://peps.python.org/pep-0686/), *Python Enhancement Proposal*, propuesta de mejora de Python). Como este curso funciona con Python 3.11 o más nuevo, **todos los `open` del curso llevan `encoding="utf-8"`** de forma explícita: así el programa se comporta igual en cualquier computadora y en cualquier versión.

Dos casos que vas a encontrar. Si un archivo viene de un programa que lo guardó en latin-1 y lo abres como UTF-8, Python no adivina: se detiene con `UnicodeDecodeError`, por ejemplo `'utf-8' codec can't decode byte 0xe9 in position 3: unexpected end of data` para los bytes de «Café» en latin-1. La solución es abrirlo con la codificación correcta (`encoding="latin-1"`). Y los archivos «CSV UTF-8» que exporta Excel empiezan con una marca invisible, el **BOM** (*byte order mark*, marca de orden de bytes), que sin cuidado aparece como un carácter raro pegado al primer nombre de columna: se abren con `encoding="utf-8-sig"`.

## CSV con el módulo `csv`

El registro tiene un archivo hecho: `datos/gastos.csv`. Un **CSV** (*comma-separated values*, valores separados por comas) es un archivo de texto con una línea por fila y las columnas separadas por comas, la primera línea con los nombres de las columnas. Es lo que se obtiene al exportar una hoja de cálculo como texto, y cualquier hoja de cálculo lo abre.

> **Imagínalo así.** Es una hoja de cuaderno rayada donde cada renglón es un gasto y cada columna, un dato, escrita sin las rayas: en su lugar, una coma entre dato y dato. Se lee de izquierda a derecha, renglón por renglón, y por eso cualquier programa puede leerla.

Con lo que ya sabes de cadenas, leer un CSV parece fácil: `linea.split(",")`. Falla con el primer gasto que tenga una coma en su descripción: «Pan, leche y huevos» se partiría en dos columnas. El formato lo resuelve entrecomillando los campos que traen comas, y entender esas reglas es justo lo que hace el módulo `csv`. Hay dos maneras de leer. `csv.reader` entrega cada fila como una lista de textos, y `csv.DictReader` usa la primera línea como nombres y entrega cada fila como un diccionario, que es mucho más legible. Este es `05_leer_csv.py`:

```
import csv
from decimal import Decimal

gastos = []
with open("datos/gastos.csv", encoding="utf-8", newline="") as f:
    for fila in csv.DictReader(f):
        gastos.append({
            "fecha": fila["fecha"],
            "descripcion": fila["descripcion"],
            "categoria": fila["categoria"],
            "monto": Decimal(fila["monto"]),     # todo llega como texto: hay que convertir
        })

print(gastos[0])
print("gastos:", len(gastos))
print("total:", sum(g["monto"] for g in gastos))
```

```
{'fecha': '2026-11-03', 'descripcion': 'Mercado', 'categoria': 'comida', 'monto': Decimal('42.30')}
gastos: 12
total: 275.99
```

Dos detalles. El primero: **todo lo que se lee de un CSV es texto**, incluso los montos. El módulo no sabe que `42.30` es un número, y por eso el programa lo convierte a `Decimal`, como ya hiciste con el dinero en el [capítulo 2](https://aaramirez.github.io/programacion-python/02-valores-tipos-y-cadenas.html). Los 12 gastos suman 275,99 USD, la cifra de todo el curso. El segundo: `newline=""` en el `open`. Le pide a Python que no traduzca los saltos de línea, porque el módulo `csv` se encarga de ellos (incluso los que van dentro de un campo entrecomillado). Ponlo siempre que abras un CSV, para leer o para escribir.

Para escribir, `csv.DictWriter` hace lo inverso: recibe los nombres de las columnas, escribe el encabezado con `writeheader()` y las filas con `writerows()`. En `06_guardar_csv.py`, uno de los gastos tiene comas en la descripción:

```
with open(ruta, "w", encoding="utf-8", newline="") as f:
    escritor = csv.DictWriter(f, fieldnames=["fecha", "descripcion", "categoria", "monto"])
    escritor.writeheader()
    escritor.writerows(diciembre)
```

```
fecha,descripcion,categoria,monto
2026-12-01,Mercado,comida,45.10
2026-12-02,Taxi,transporte,6.40
2026-12-09,"Pan, leche y huevos",comida,9.80
```

El módulo puso las comillas solo donde hacían falta, y al leerlo de nuevo recupera «Pan, leche y huevos» entera, en una sola columna. Si quieres ver lo que el módulo evita, prueba lo mismo en el editor del laboratorio de la sección siguiente. Un último aviso sobre los CSV de la vida real: en muchos países de habla hispana, las hojas de cálculo usan la coma como separador decimal (como en «45,10»), así que exportan sus CSV con **punto y coma** (`;`) como separador. Si tus columnas llegan juntas en una sola, el archivo usa otro separador: `csv.DictReader(f, delimiter=";")`.

## JSON con el módulo `json`

Un CSV es una tabla: filas y columnas, todo plano. Pero no todos los datos son tablas. Un gasto con etiquetas, una lista de gastos por mes y dentro de cada mes la lista de sus gastos: eso tiene forma de árbol. Para esos datos existe **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript), un formato de texto que describe objetos, listas, textos, números y valores de verdad.

> **Imagínalo así.** Si el CSV es una hoja de cuaderno rayada, JSON es una ficha con campos rotulados: cada dato lleva escrito su nombre al lado, y una ficha puede contener otras fichas. Es más larga de escribir, pero se lee sola: no hay que recordar qué era la tercera columna.

JSON salió de la sintaxis con que JavaScript escribe objetos, pero lo entienden todos los lenguajes y hoy es el formato con el que casi todas las aplicaciones web intercambian datos (está estandarizado en el [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259), *Request for Comments*, petición de comentarios, el tipo de documento con que se publican los estándares de Internet, y en ECMA-404, de la organización ECMA International). Los tipos de JSON se parecen mucho a los de Python:

| JSON | Python |
|---|---|
| objeto `{"monto": "3.20"}` | `dict` |
| lista `[1, 2]` | `list` |
| texto `"Café"` | `str` |
| número `3.2` | `int` o `float` |
| `true`, `false` | `True`, `False` |
| `null` | `None` |

El módulo `json` convierte en los dos sentidos. Convertir un objeto de Python en texto JSON es **serializar** (*serialize*): `json.dumps(objeto)` devuelve el texto, y `json.dump(objeto, archivo)` lo escribe en un archivo abierto. El camino inverso, `json.loads(texto)` y `json.load(archivo)`, reconstruye el objeto. (La `s` de `dumps` y `loads` es de *string*, texto.) Este es `07_json.py`, con un gasto:

```
import json
from decimal import Decimal

gasto = {"fecha": "2026-12-07", "descripcion": "Café", "categoria": "comida", "monto": Decimal("3.20")}

# json no sabe guardar un Decimal: se guarda como texto, que no pierde ni un centavo.
guardable = {**gasto, "monto": str(gasto["monto"])}

texto = json.dumps(guardable, ensure_ascii=False)
print(texto)
print(json.loads(texto) == guardable)
```

```
{"fecha": "2026-12-07", "descripcion": "Café", "categoria": "comida", "monto": "3.20"}
True
```

Tres cosas para no tropezar. Primera: JSON no conoce `Decimal` ni `date`. `json.dumps` con un `Decimal` falla con `TypeError: Object of type Decimal is not JSON serializable`, y con una fecha, igual. Por eso el registro guarda el monto como el texto `"3.20"` (que no pierde centavos, a diferencia de un `float`) y la fecha como `"2026-12-07"`; al leer, vuelve a convertirlos. Segunda: el viaje de ida y vuelta no es idéntico. Una tupla vuelve como lista, y las claves de un diccionario siempre quedan como texto: `json.dumps({1: "a"})` da `{"1": "a"}`. Tercera: `ensure_ascii=False` deja las tildes como son; sin él, `json.dumps` escribe «Café» como `"Caf\u00e9"`, que sigue siendo JSON válido pero ilegible para una persona. `indent=2` hace lo contrario por la legibilidad: cada campo en su línea y con sangría.

Y ahora la comparación que da título al laboratorio. `08_csv_a_json.py` lee los 12 gastos del CSV y los escribe como JSON:

```
CSV:  408 caracteres
JSON: 1360 caracteres
gastos en el JSON: 12 | total: 275.99
{'fecha': '2026-11-03', 'descripcion': 'Mercado', 'categoria': 'comida', 'monto': '42.30'}
```

Los mismos 12 gastos ocupan 408 caracteres en el CSV y 1.360 en el JSON con `indent=2`, unas 3,3 veces más. El CSV escribe los nombres de las columnas una sola vez; el JSON los repite en cada gasto. A cambio, el JSON dice qué es cada dato sin mirar el encabezado y puede anidar. No hay un formato mejor: el CSV para tablas planas que se abren en una hoja de cálculo, el JSON para datos con estructura que intercambian programas.

*Diagrama: **El mismo gasto en CSV y en JSON.** Dos paneles de código lado a lado. A la izquierda, el CSV: el encabezado `fecha,descripcion,categoria,monto` y dos filas, `2026-12-07,Café,comida,3.20` y `2026-12-09,"Pan, leche y huevos",comida,9.80`, con las comillas de la segunda resaltadas. A la derecha, el JSON de los mismos dos gastos: una lista de dos objetos, cada uno con sus cuatro campos rotulados. Debajo de cada panel, sus rasgos: el CSV, «compacto, una fila por gasto, todo es texto, se abre en una hoja de cálculo»; el JSON, «cada dato con su nombre, puede anidarse, tipos básicos, lo usan las aplicaciones web».* ([ver el diagrama](https://aaramirez.github.io/programacion-python/09-archivos.html#09-diagrama-5))

> **Laboratorio interactivo: Un sistema de archivos en la página: guarda gastos en CSV y en JSON, ábrelos y compara cómo se ven**
>
> El laboratorio trae un disco virtual con `datos/gastos.csv`. Elige un programa (guardar en CSV, guardar en JSON, o agregar un gasto con comas en la descripción), edítalo si quieres y pulsa «Ejecutar»: Python corre en la página y los archivos que el programa escribe aparecen en un explorador. Toca cada archivo para ver su contenido, y mira debajo cuántos caracteres ocupa cada formato.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/09-archivos.html#09-lab-2

### Práctica (en el navegador): Un gasto con comas, escrito con `csv` y escrito a mano

Vas a escribir la misma fila de dos maneras en el editor del laboratorio «Un sistema de archivos en la página», en esta misma página, y a leerla de vuelta para ver cuál sobrevive.

1. En el laboratorio, elige el programa «Agregar un gasto con comas» y pulsa «Ejecutar». Escribe `diciembre.csv` con `csv.writer` y lo lee de vuelta contando las columnas.
2. Toca el archivo `diciembre.csv` y mira cómo quedó la descripción «Pan, leche y huevos».
3. En el programa, borra la línea `escritor = csv.writer(f)` y reemplaza la siguiente por una fila escrita a mano: `f.write(fecha + "," + descripcion + "," + categoria + "," + monto + "\n")`. Ejecuta otra vez.
4. Compara el archivo y la cuenta de columnas que muestra la lectura.

**Qué observar:** con el módulo `csv`, la descripción aparece entre comillas, `"Pan, leche y huevos"`, y la fila sigue teniendo 4 columnas al leerla. Con la fila armada a mano, la coma de la descripción queda suelta y al leerla aparecen 5 columnas: el monto cae en una columna que no le corresponde. Armar el CSV a mano funciona hasta el primer dato con una coma, y el módulo existe para ese caso.

### En otros lenguajes

El mismo gasto guardado y leído como JSON, en JavaScript con Node. `JSON.stringify` es el `json.dumps` de JavaScript y `JSON.parse`, su `json.loads`:

```
const fs = require("node:fs");
const gasto = { fecha: "2026-12-07", descripcion: "Café", categoria: "comida", monto: "3.20" };
fs.writeFileSync("gasto.json", JSON.stringify(gasto, null, 2), "utf-8");
const leido = JSON.parse(fs.readFileSync("gasto.json", "utf-8"));
console.log(leido.descripcion);   // Café
```

Las ideas son las mismas: la ruta, la codificación explícita (`"utf-8"`) y la conversión entre el objeto y el texto. Cambia que en JavaScript no hace falta un `with`: `readFileSync` abre, lee y cierra dentro de la misma llamada.

## Leer archivos grandes línea por línea, con un generador

Los 12 gastos caben en cualquier parte. Pero un registro de años, o el archivo de movimientos de un banco, puede tener millones de líneas, y leerlo entero con `readlines()` o `read()` lo carga completo en la memoria. Hay otra manera, y ya la conoces: el archivo mismo es un iterador.

> **Imagínalo así.** Es la diferencia entre fotocopiar todo un libro de cuentas para leerlo en la mesa y leerlo en el estante, renglón por renglón, anotando lo que importa y pasando a la siguiente página. La primera necesita una mesa tan grande como el libro; la segunda, un solo renglón de espacio, sin importar cuántos renglones tenga el libro.

Cuando recorres un archivo con `for linea in f`, Python lee y entrega **una línea por vuelta**, sin cargar el resto. Si lo combinas con un generador, como el del [capítulo 5](https://aaramirez.github.io/programacion-python/05-iteradores-y-generadores.html), armas una tubería: el archivo entrega una línea, el generador la convierte en un gasto, otro filtra y el último suma, y en cada momento solo hay un gasto «en vuelo». Este es `09_leer_por_lineas.py`:

```
def gastos_del_archivo(ruta):
    """Produce un gasto por vez. Mientras nadie pide el siguiente, el archivo no avanza."""
    with open(ruta, encoding="utf-8", newline="") as f:
        for fila in csv.DictReader(f):
            yield {**fila, "monto": Decimal(fila["monto"])}

def solo(categoria, gastos):
    return (g for g in gastos if g["categoria"] == categoria)

tuberia = solo("comida", gastos_del_archivo("datos/gastos.csv"))
print(type(tuberia).__name__)         # un generador: todavía no leyó nada
print(next(tuberia))                  # leyó hasta encontrar el primero de comida
total = sum(g["monto"] for g in solo("comida", gastos_del_archivo("datos/gastos.csv")))
print("comida:", total)
```

```
generator
{'fecha': '2026-11-03', 'descripcion': 'Mercado', 'categoria': 'comida', 'monto': Decimal('42.30')}
comida: 129.25
```

Crear la tubería no lee nada; el archivo recién se abre cuando `next` pide el primer gasto, y se cierra cuando el generador termina. La suma de la categoría `comida` da 129,25 USD, igual que con la lista: los resultados son los mismos y cambia lo que ocupa la memoria. Esa función, `gastos_del_archivo`, es casi igual a `leer_gastos` del paquete `registro` que usarás en el [capítulo 11](https://aaramirez.github.io/programacion-python/11-proyecto-final.html).

*Diagrama: **La tubería de un archivo a una suma.** De izquierda a derecha, cinco cajas unidas por flechas: el archivo `gastos.csv` en el disco, `DictReader` («una fila a la vez»), `gastos_del_archivo` («la convierte en un gasto con `Decimal`»), `solo("comida")` («deja pasar solo los de comida») y `sum` («acumula el total»). Encima de las flechas, un solo gasto viaja a la vez, marcado con un punto. Debajo de la tubería, dos franjas de memoria con la misma escala: arriba, `readlines()` con una barra larga que ocupa casi todo («todas las líneas a la vez»); abajo, la tubería con una barra mínima («una línea a la vez»).* ([ver el diagrama](https://aaramirez.github.io/programacion-python/09-archivos.html#09-diagrama-6))

Eso se puede medir. `11_archivo_grande.py` crea en una carpeta temporal un CSV de 300.000 gastos (unos 10 MB, que se borra al terminar), suma sus montos de las dos maneras y mide con `tracemalloc` la memoria máxima que Python pidió:

```
archivo de 300000 líneas, 9.9 MB en el disco
todo de una vez  total 13530000.00  memoria máxima   24519.5 KB
de a una línea   total 13530000.00  memoria máxima      34.6 KB
```

(Estas cifras son de una corrida en Windows con Python 3.12; en tu computador cambiarán, pero la proporción no.) Las dos maneras dan el mismo total, 13.530.000,00. Leer todo de una vez usó unos 24,5 MB; ir de a una línea, unos 35 KB, cerca de 700 veces menos. Y la diferencia crece con el archivo: lo que pide la primera es proporcional al número de líneas; lo que pide la segunda no depende de él. Para 12 gastos da igual; para el archivo de un año, no.

> **En la práctica.** **CSV y JSON son el idioma común entre programas.** Casi todo sistema que maneja datos sabe exportar a CSV: el banco entrega tus movimientos así, las hojas de cálculo guardan así, y los portales de datos abiertos de muchos gobiernos publican sus tablas en CSV. JSON es el formato con que hablan casi todas las interfaces de programación de servicios web y el que usan los archivos de configuración de muchas herramientas. Por eso el registro de gastos guarda en esos dos formatos y no en uno propio: cualquier otro programa, de este curso o de otro (las bibliotecas de análisis de datos que verás en [Ciencia de datos](https://aaramirez.github.io/ciencia-de-datos/temario.html) leen un CSV en una línea), puede abrir los datos sin pedirte permiso. Cuando un archivo de texto se queda corto (muchos usuarios a la vez, búsquedas complejas, millones de filas), el paso siguiente es una base de datos, y Python trae una pequeña, SQLite, en su biblioteca estándar.

## Lo que te llevas

**Guardar en formatos de texto abiertos que otro programa pueda leer.** Una ruta relativa se cuenta desde la carpeta donde corres el programa y una absoluta, desde la raíz del disco; `pathlib` las escribe bien en cualquier sistema. `with open(ruta, modo, encoding="utf-8")` abre el archivo y lo cierra solo: `"r"` lee, `"w"` vacía y escribe, `"a"` agrega y `"x"` se niega a pisar uno existente. Un archivo guarda bytes, no letras: la codificación es el cuaderno que los traduce, y escribirla siempre con `encoding="utf-8"` evita que una tilde se convierta en «Ã©». El módulo `csv` lee y escribe tablas y respeta las comas dentro de un dato; todo lo que lee es texto, y los montos se convierten a `Decimal`. El módulo `json` guarda estructuras con nombres, pero no conoce `Decimal` ni `date`, así que se guardan como texto. Y un archivo grande se recorre línea por línea, con un generador, para no cargarlo entero. En el próximo capítulo, el registro aprende qué hacer cuando abrir, leer o convertir un dato sale mal.

## Pruébate

### Pruébate

- **Corres `python 02_leer_texto.py` dentro de la carpeta `cap09_archivos` y el programa abre `datos/gastos.csv`. ¿Qué pasa y por qué?**
  Respuesta: Falla con `FileNotFoundError`. Una ruta relativa se cuenta desde el directorio actual, y desde `cap09_archivos` Python busca `cap09_archivos/datos/gastos.csv`, que no existe. Los programas del curso se corren desde la raíz del proyecto.
- **¿Qué le pasa a un archivo que ya tenía 12 gastos si lo abres con `"w"` y no escribes nada?**
  Respuesta: Queda vacío. El modo `"w"` borra el contenido existente apenas abre el archivo, antes de escribir. Para agregar sin perder lo anterior se usa `"a"`.
- **¿Para qué sirve `with` al abrir un archivo?**
  Respuesta: Cierra el archivo al salir del bloque, también si algo falló a la mitad. Al cerrar, lo escrito en el búfer llega al disco y el sistema libera el archivo.
- **Un archivo guardado en UTF-8 muestra «CafÃ©» al abrirlo. ¿Qué pasó?**
  Respuesta: Se leyó con otra codificación, como latin-1. Los dos bytes de la «é» en UTF-8 se interpretaron como dos caracteres sueltos. Se corrige abriéndolo con `encoding="utf-8"`.
- **¿Por qué `linea.split(",")` no alcanza para leer un CSV?**
  Respuesta: Porque un dato puede traer comas dentro, como «Pan, leche y huevos». El formato lo entrecomilla, y el módulo `csv` entiende esas comillas; `split` parte el dato en dos columnas.
- **¿Por qué el registro guarda el monto como `"3.20"` y no como el número `3.2` en el JSON?**
  Respuesta: Porque `json` no sabe guardar un `Decimal`, y convertirlo a `float` perdería la exactitud de los centavos. Guardado como texto, al leerlo se vuelve a convertir a `Decimal` sin pérdida.
- **¿Por qué leer un archivo de a una línea usa mucha menos memoria que `readlines()`?**
  Respuesta: Porque `for linea in f` entrega una línea por vuelta y la descarta al pasar a la siguiente, en lugar de guardar todas en una lista. En la medición del capítulo, 300.000 líneas ocuparon unos 35 KB así y unos 24,5 MB de la otra manera.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué existe el BOM y por qué UTF-8 no lo necesita aunque Excel se lo ponga a un CSV?
   Pista: busca «BOM UTF-8 byte order mark».
2. ¿Por qué Windows termina las líneas con `\r\n` y macOS y Linux con `\n`, y de dónde viene la diferencia?
   Pista: busca «retorno de carro salto de línea historia teletipo».
3. ¿Qué hace el método `flush()` de un archivo abierto, y en qué se diferencia de cerrarlo?
   Pista: busca «Python file flush os.fsync».
4. ¿Qué es el formato JSON Lines y cuándo conviene más que un solo documento JSON?
   Pista: busca «JSON Lines ndjson».
5. ¿Por qué se advierte que nunca hay que abrir con `pickle` un archivo que viene de otra persona?
   Pista: busca «pickle seguridad Python».
6. ¿Cómo se guarda y se consulta una tabla de gastos con el módulo `sqlite3` desde Python?
   Pista: busca «Python sqlite3 tutorial».

## Para saber más

### Para saber más

- [Lectura y escritura de archivos](https://docs.python.org/es/3/tutorial/inputoutput.html) · la sección del tutorial oficial de Python sobre open, with y los métodos de lectura, en español
- [pathlib: rutas de sistema de archivos orientadas a objetos](https://docs.python.org/es/3/library/pathlib.html) · todas las propiedades y los métodos de Path, en español
- [csv: lectura y escritura de archivos CSV](https://docs.python.org/es/3/library/csv.html) · reader, writer, DictReader, DictWriter y los parámetros de formato, en español
- [json: codificador y decodificador de JSON](https://docs.python.org/es/3/library/json.html) · dump, load, indent, ensure_ascii y la tabla de tipos, en español
- [Cómo trabajar con Unicode](https://docs.python.org/es/3/howto/unicode.html) · qué es Unicode, qué es una codificación y cómo trata Python el texto, en español
- [RFC 8259: el formato JSON](https://www.rfc-editor.org/rfc/rfc8259) · la especificación oficial de JSON, en inglés

---

# Excepciones en Python

*El registro de gastos ya guarda y lee archivos, pero todavía se cae con el primer dato malo: un monto escrito con letras, una fecha que no existe, un archivo que falta. En este capítulo aprendes a la manera de Python a leer el aviso que da cuando algo falla, a atrapar exactamente el error que esperas y dejar pasar los demás, a crear las excepciones propias del registro (MontoInvalido, CategoriaDesconocida, FechaInvalida) y a limpiar lo que abriste aunque todo salga mal.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-python/10-excepciones.html.

## Un error es una excepción: lo común está en Fundamentos y lo propio de Python, aquí

Un programa que lee un monto que escribió una persona, o un archivo que preparó otra, recibe de vez en cuando algo que no esperaba. El registro de gastos del capítulo 9 abre `datos/gastos.csv` con cuidado, pero si el archivo no está, o si una fila dice `seis` donde iba un número, el programa se detiene a la mitad con un mensaje en inglés. Hay que decidir qué hacer en cada caso, y no es lo mismo: un archivo que falta se puede tratar como «registro vacío»; un monto imposible, como «rechaza ese gasto y avisa por qué».

Qué es un error, las tres familias (de sintaxis, de ejecución y de lógica), cómo leer un mensaje, cómo depurar con método y cómo validar la entrada con un `try` sencillo están en [Fundamentos de programación, capítulo 12](https://aaramirez.github.io/fundamentos-programacion/12-errores.html), y aquí no se repiten. Este capítulo trata lo propio de Python: su manera de modelar los errores.

> **Imagínalo así.** Piensa en una cadena de mando. La persona que atiende la caja encuentra un billete falso. Si es algo que ella sabe resolver, lo resuelve. Si no, no lo esconde ni se queda parada: avisa a su supervisor, y este a su jefe, y así hasta que alguien sabe qué hacer. Si el aviso llega hasta arriba y nadie lo atiende, la tienda cierra ese día. En Python, el aviso es una **excepción** (*exception*): un objeto que describe qué falló y que sube por las funciones que se estaban ejecutando hasta que alguien lo **atrapa** (*catch*). Si llega arriba sin que nadie lo atrape, el programa termina y Python imprime el recorrido del aviso.

A diferencia de lenguajes donde las funciones devuelven códigos de error que hay que revisar a mano, en Python una función que no puede cumplir su tarea **lanza** (*raise*) una excepción, y quien llamó no tiene que revisar nada si no sabe resolver el problema: la excepción sigue su camino sola. Los cuatro verbos de este capítulo son lanzar (`raise`), atrapar (`except`), limpiar (`finally` y `with`) y declarar qué clase de problema es (las clases de excepción). La idea de fondo, que se llama **EAFP** (*easier to ask forgiveness than permission*, es más fácil pedir perdón que permiso), es lo típico de Python: en lugar de comprobar antes si todo está bien, se intenta hacer lo que se quiere y se atrapa el error si ocurre. Su opuesto es **LBYL** (*look before you leap*, mira antes de saltar), que es lo que hace un `if` que pregunta antes de actuar. Los dos estilos existen; en Python, el primero suele ser más corto y más seguro con archivos y datos de fuera, porque entre mirar y actuar las cosas pueden cambiar (el archivo que existía hace un instante ya no está).

## El traceback de Python y los nombres de sus excepciones más comunes

Cuando una excepción llega hasta arriba sin que nadie la atrape, Python imprime su **traceback** (*rastro de las llamadas*). `01_traceback.py` tiene tres funciones encadenadas y un monto con letras:

```
def convertir(texto):
    return float(texto)

def leer_monto(texto):
    monto = convertir(texto)
    return monto

print(leer_monto("45.10"))
print(leer_monto("doce"))
print("esta línea nunca se imprime")
```

```
45.1
Traceback (most recent call last):
  File "…\cap10_excepciones\01_traceback.py", line 14, in <module>
    print(leer_monto("doce"))
          ^^^^^^^^^^^^^^^^^^
  File "…\cap10_excepciones\01_traceback.py", line 9, in leer_monto
    monto = convertir(texto)
            ^^^^^^^^^^^^^^^^
  File "…\cap10_excepciones\01_traceback.py", line 5, in convertir
    return float(texto)
           ^^^^^^^^^^^^
ValueError: could not convert string to float: 'doce'
```

(La ruta va acortada con `…`; en tu terminal aparece completa.) Cómo se lee un traceback (la última línea dice qué pasó, las líneas `File` dicen dónde, y se leen de abajo hacia arriba) lo viste en el [capítulo 12 de Fundamentos](https://aaramirez.github.io/fundamentos-programacion/12-errores.html). Lo que aporta Python es que el nombre de cada error es una pista precisa: `ValueError` dice que el tipo del dato era correcto (un texto) pero su valor no (no tiene forma de número). Dos cosas más sobre este ejemplo. La primera línea, `45.1`, sí se imprimió: el programa funcionó hasta el segundo `print`. Y las tres líneas `File` cuentan el camino completo: `<module>` llamó a `leer_monto`, que llamó a `convertir`, donde ocurrió el error.

*Diagrama: **Las partes del traceback de `01_traceback.py`.** El rastro completo en letra monoespaciada, con rótulos a la derecha. `Traceback (most recent call last):` está rotulado «la llamada más reciente va al final». Las tres líneas `File`, con su línea de código debajo, están rotuladas «el camino: del programa principal (`<module>`) a la función donde ocurrió». Una flecha lateral de abajo hacia arriba dice «se lee de abajo hacia arriba». Los signos `^^^^` debajo del código están rotulados «qué parte de la línea falló». La última línea va resaltada y partida en dos: `ValueError` («la clase de la excepción: qué tipo de problema») y `could not convert string to float: 'doce'` («el mensaje: el detalle, con el dato que falló»).* ([ver el diagrama](https://aaramirez.github.io/programacion-python/10-excepciones.html#10-diagrama-1))

Una excepción no es solo un mensaje: es un **objeto** (el [capítulo 6](https://aaramirez.github.io/programacion-python/06-clases-y-objetos.html) explica qué es) de una clase cuyo nombre importa, como `ValueError`, y con un texto, `e.args`. Python trae más de sesenta clases de excepciones, pero en la práctica se usan pocas. `02_nombres_comunes.py` provoca doce a propósito y muestra el nombre y el mensaje real de cada una:

| Qué se intenta | Excepción | Mensaje |
|---|---|---|
| `float("doce")` | `ValueError` | `could not convert string to float: 'doce'` |
| `"Total: " + 87.4` | `TypeError` | `can only concatenate str (not "float") to str` |
| `sum([]) / len([])` | `ZeroDivisionError` | `division by zero` |
| `[45.10, 6.40][5]` | `IndexError` | `list index out of range` |
| `{"descripcion": "Taxi"}["monto"]` | `KeyError` | `'monto'` |
| `totl` | `NameError` | `name 'totl' is not defined` |
| `"Taxi".agregar()` | `AttributeError` | `'str' object has no attribute 'agregar'` |
| `open("datos/nada.csv")` | `FileNotFoundError` | `[Errno 2] No such file or directory: 'datos/nada.csv'` |
| `int("12,50")` | `ValueError` | `invalid literal for int() with base 10: '12,50'` |
| `next(iter([]))` | `StopIteration` | (sin mensaje) |
| `import no_existe` | `ModuleNotFoundError` | `No module named 'no_existe'` |
| `Decimal("doce")` | `InvalidOperation` | `[<class 'decimal.ConversionSyntax'>]` |

(Los mensajes pueden cambiar un poco entre versiones de Python: en las más nuevas a veces suman una sugerencia, como `Did you mean: 'total'?`.) Cada una cuenta algo distinto. `ValueError` y `TypeError` dicen que un dato no sirve (por su valor o por su tipo). `IndexError` y `KeyError` dicen que se buscó donde no hay nada, y `KeyError` es, de todas, la que más se ve al trabajar con diccionarios. `NameError` y `AttributeError` casi siempre son errores de escritura del programa, no de los datos. `FileNotFoundError` es el archivo que falta, que viste en el capítulo anterior, y `StopIteration` es el aviso con que un iterador dice que no tiene más elementos: ya lo conoces del [capítulo 5](https://aaramirez.github.io/programacion-python/05-iteradores-y-generadores.html), y `for` lo atrapa por ti. La última, `InvalidOperation`, es la del módulo `decimal`, la que pasa cuando un texto no se puede convertir a `Decimal`, y es la que peor se explica a sí misma: la usará el registro más adelante.

### Práctica (en la terminal): Lee un traceback de tres llamadas

Vas a correr el programa que falla a propósito, leer su rastro y cambiar el dato para ver el otro mensaje. Abre una terminal en la carpeta `gastos`, con el entorno virtual activo.

```
python cap10_excepciones/01_traceback.py
```

1. Corre el programa y lee la última línea: ¿qué clase de excepción es y qué dice?
2. Cuenta las líneas `File` y anota, de abajo hacia arriba, el nombre de la función de cada una.
3. Abre `01_traceback.py` en tu editor, cambia `"doce"` por `"12,50"` y vuelve a correrlo.
4. Cámbialo por `""` (dos comillas sin nada) y córrelo otra vez.

**Qué observar:** el programa imprime `45.1` y después el rastro, con tres líneas `File`: `convertir`, `leer_monto` y `<module>`, de abajo hacia arriba, y termina en `ValueError`. Con `"12,50"`, el mensaje dice `could not convert string to float: '12,50'`: Python solo reconoce el punto como separador decimal, no la coma. Con la cadena vacía, `could not convert string to float: ''`. El tipo de error es el mismo y el detalle del mensaje cambia con el dato.

## `try`, `except`, `else` y `finally`

Para que el programa no termine, se envuelve lo que puede fallar en un `try` (intenta). Si ocurre la excepción que esperas, Python salta al `except` que la nombra y el programa sigue. Esta estructura tiene cuatro bloques, y cada uno tiene un momento. `03_try_except.py` imprime un mensaje en cada uno para que se vea el orden:

```
def leer_monto(texto):
    print(f"leyendo {texto!r}")
    try:
        monto = float(texto)
    except ValueError:
        print("  except: no es un número")
        return None
    else:
        print(f"  else: se convirtió a {monto}")
        return monto
    finally:
        print("  finally: esto pasa siempre")

for texto in ["45.10", "doce"]:
    resultado = leer_monto(texto)
    print("  resultado:", resultado)
```

```
leyendo '45.10'
  else: se convirtió a 45.1
  finally: esto pasa siempre
  resultado: 45.1
leyendo 'doce'
  except: no es un número
  finally: esto pasa siempre
  resultado: None
```

- **`try`**: el bloque de lo que puede fallar. Debe ser corto: solo las líneas donde esperas el error, no todo el programa.
- **`except ValueError`**: corre solo si el `try` lanzó esa excepción (o una de sus clases hijas, como verás en la sección siguiente). Si el `try` no falla, se salta.
- **`else`**: corre solo si el `try` terminó **sin** excepción. Es el lugar para lo que depende de que todo salió bien. Parece lo mismo que poner esas líneas al final del `try`, pero no: una excepción en el `else` no la atrapa el `except` de arriba, de modo que el `try` queda solo con lo que quieres vigilar.
- **`finally`**: corre **siempre**: haya habido excepción o no, se haya atrapado o no, y aun si el bloque hace un `return`, como aquí. Fíjate en la salida: en los dos casos `finally` se imprime antes de que la función devuelva su resultado.

`except` puede traer un nombre con `as`, que da acceso a la excepción misma (`except ValueError as e:`, y `str(e)` es su mensaje), y un solo `except` puede atrapar varias clases a la vez si las das en una tupla: `except (ValueError, TypeError):`. Y puedes poner varios `except` seguidos, uno por cada clase que quieras tratar distinto.

*Diagrama: **El camino de `try`, `except`, `else` y `finally`.** Un diagrama de flujo de arriba hacia abajo. Primero la caja `try:` con «el código que puede fallar». De ella sale un rombo: «¿lanzó una excepción?». Por el no, una flecha verde baja a `else:` «solo si no falló» y de ahí a `finally:`. Por el sí, otro rombo: «¿hay un `except` que la nombre?». Por el sí, una flecha baja a `except Clase:` «trata el error» y de ahí a `finally:`. Por el no, una flecha naranja va directo a `finally:` y de ahí sigue hacia arriba, con la etiqueta «la excepción sigue su camino por las funciones que llamaron». `finally:` está resaltado con el texto «siempre corre». Al costado, el ejemplo de `leer_monto`: `"45.10"` recorre el camino verde y `"doce"`, el del `except`.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/10-excepciones.html#10-diagrama-2))

Si quieres leer un monto de una persona, el `try` con `except ValueError` es lo mínimo. Pero hay una trampa conocida de este estilo: tomarlo como un permiso para atrapar todo. La siguiente sección es sobre eso.

## La jerarquía de excepciones: atrapar el error preciso, no todos

Las excepciones de Python forman un árbol de clases: cada una es un caso particular de su clase madre. `ZeroDivisionError` es una `ArithmeticError`, que es una `Exception`. `04_jerarquia.py` imprime la cadena de herencia de cinco de ellas:

```
ValueError -> Exception -> BaseException
KeyError -> LookupError -> Exception -> BaseException
ZeroDivisionError -> ArithmeticError -> Exception -> BaseException
FileNotFoundError -> OSError -> Exception -> BaseException
UnicodeDecodeError -> UnicodeError -> ValueError -> Exception -> BaseException
```

Un `except` atrapa la clase que nombras **y todas sus descendientes**. Por eso `except LookupError` atrapa tanto un `IndexError` (una lista) como un `KeyError` (un diccionario), y `except OSError` atrapa `FileNotFoundError`, `PermissionError` y `FileExistsError`. Y `UnicodeDecodeError`, el que aparece cuando un archivo no está en **UTF-8** (*Unicode Transformation Format* de 8 bits, la codificación de texto que usa el curso, capítulo 9) y se lee como si lo estuviera, es a la vez un `UnicodeError` y un `ValueError`.

> **Imagínalo así.** Es como los departamentos de una tienda. Una queja dirigida a «Atención al cliente» la puede recibir cualquier persona del departamento, sea de devoluciones o de garantías. Una queja dirigida a «Devoluciones» solo la atiende esa persona. Si escribes `except Exception`, estás diciendo «cualquier queja, de cualquiera», y todo lo que llegue ahí lo atiende tu bloque: también las que no entiendes.

*Diagrama: **El árbol de las excepciones más comunes.** En la raíz, `BaseException`, con tres ramas: `Exception` (resaltada: de ella cuelga casi todo lo que se atrapa), `KeyboardInterrupt` (Ctrl+C) y `SystemExit` (`sys.exit`). Bajo `Exception`, a la izquierda: `ArithmeticError` con `ZeroDivisionError` y `OverflowError`; `LookupError` con `IndexError` y `KeyError`; `OSError` con `FileNotFoundError`, `PermissionError` y `FileExistsError`; `ValueError` con `UnicodeError` y, bajo ella, `UnicodeDecodeError`; y `ImportError` con `ModuleNotFoundError`. A la derecha, ramas sueltas: `TypeError`, `NameError`, `AttributeError` y `StopIteration`. Una rama aparte, en naranja, muestra dónde se cuelgan las propias del registro: `ErrorDeGasto` directamente de `Exception`.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/10-excepciones.html#10-diagrama-3))

Esto tiene dos reglas prácticas.

**Primera: atrapa la clase más precisa que puedas.** `05_manejar_archivo.py` lee un archivo que puede no estar, y por eso atrapa `FileNotFoundError` y no cualquier error:

```
def leer_lineas(ruta):
    try:
        with open(ruta, encoding="utf-8") as f:
            return f.read().splitlines()
    except FileNotFoundError:
        print(f"no encuentro {ruta}: empiezo con el registro vacío")
        return []
```

```
13 líneas
no encuentro datos/gastoss.csv: empiezo con el registro vacío
0 líneas
```

Si el archivo existe pero no tienes permiso para leerlo, ese `PermissionError` **no** lo atrapa este `except`: sube y detiene el programa, con razón, porque «registro vacío» sería la respuesta equivocada y un registro vacío que se guarda después pisaría tus gastos. Una excepción que no esperabas es una información: cuando el programa la deja pasar, se entera de que hay algo que no entiende. Cuando quieres ver qué trae la excepción, `as e` te la entrega: en este caso, `e.filename` es la ruta que falló y `e.strerror` su explicación.

**Segunda: el orden de los `except` importa, y gana el primero que coincide.** En el siguiente bloque, `Exception` va antes que `ValueError` y se queda con todo; el segundo `except` nunca se ejecuta:

```
try:
    float("doce")
except Exception:
    print("lo atrapó Exception, la general")
except ValueError:
    print("lo atrapó ValueError (esta línea no se imprime nunca)")
```

```
lo atrapó Exception, la general
```

Python no avisa de este error: lo vigilan los analizadores de código (*linters*). La regla es poner primero las clases específicas y al final las generales. Y la peor versión de este problema es `except Exception: pass`, o peor aún un `except:` sin clase (que además atrapa `KeyboardInterrupt`, el Ctrl+C con que tú detienes un programa). `04_jerarquia.py` lo muestra: el programa suma 45,10 USD y después escribe `totl` en lugar de `total` (una letra de menos). Con `except Exception`, imprime `algo falló`: el mensaje que decía `name 'totl' is not defined` y la línea exacta se perdieron. Un error de programación que habría saltado a la vista queda escondido, y así los errores duran meses. Atrapar `Exception` solo es razonable en un punto muy alto del programa, para **registrar** el error con su traceback y terminar con un aviso, no para seguir como si nada.

> **Laboratorio interactivo: Árbol de excepciones: elige un `except` y mira qué errores atrapa y cuáles se le escapan**
>
> El laboratorio trae el árbol de excepciones y once errores que puedes provocar. Elige la clase del `except` y verás en el árbol cuáles son las ramas que atrapa, y en la lista cuáles de los errores quedan atrapados y cuáles se escapan. Elige un error y pulsa «Ejecutar este caso» para correrlo de verdad con ese `except`, o «Comprobar los once con Python» para que Python confirme la predicción del árbol en cada uno.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/10-excepciones.html#10-lab-1

### Práctica (en el navegador): Atrapa menos, atrapa más

Vas a usar el laboratorio «Árbol de excepciones», en esta misma página, para ver cómo cambia lo que atrapa un `except` según su altura en el árbol.

1. Elige `except ZeroDivisionError` y mira cuáles de los once errores quedan atrapados.
2. Sube a `except ArithmeticError`, después a `except Exception` y por último a `except BaseException`. Cada vez, cuenta los atrapados.
3. Elige `except LookupError` y ejecuta los casos «índice fuera de rango» y «clave que no existe».
4. Elige `except OSError` y ejecuta el caso «el archivo no existe»; después `except ValueError` con el caso «bytes que no son UTF-8».

**Qué observar:** `ZeroDivisionError` atrapa solo uno de los once. Cada subida atrapa más: `ArithmeticError` sigue atrapando uno, porque solo hay un error aritmético en la lista; `Exception` atrapa los once, y `BaseException`, los mismos once. Con `LookupError`, los dos casos quedan atrapados aunque son errores distintos (`IndexError` y `KeyError`) porque los dos son hijos de esa clase. Y `except ValueError` atrapa el `UnicodeDecodeError`: una excepción hija se atrapa con el nombre de su madre.

## `raise` y excepciones propias

Las excepciones de Python describen problemas del lenguaje: un valor inválido, una clave que falta. Pero el registro de gastos tiene sus propias reglas: un monto mayor que cero, una categoría de la lista, una fecha con forma `AAAA-MM-DD`. Cuando una de ellas se rompe, lo más claro es lanzar una excepción **con el nombre del problema del registro**. Se lanza con `raise` y se crea una clase propia heredando de `Exception`:

```
class ErrorDeGasto(Exception):
    """Un gasto que no se puede registrar."""

class MontoInvalido(ErrorDeGasto):
    """El monto no es un número o no es mayor que cero."""

class CategoriaDesconocida(ErrorDeGasto):
    """La categoría no está en la lista de categorías del registro."""

class FechaInvalida(ErrorDeGasto):
    """La fecha no tiene la forma AAAA-MM-DD o no existe."""
```

No hace falta nada más: una clase vacía heredada de `Exception` ya es una excepción completa, con su mensaje. Lo importante es el diseño: las tres excepciones heredan de una **madre propia**, `ErrorDeGasto`. Quien llama puede atrapar `MontoInvalido` si le interesa solo el monto, o `ErrorDeGasto` para atrapar cualquier problema de un gasto, sin enterarse de cuántas hijas hay. Es la jerarquía de la sección anterior, pero hecha a la medida. La regla de nombres: sustantivos que dicen *qué* falló (`MontoInvalido`), no *dónde* ni *cómo*.

Con las clases listas, la validación lanza con `raise` y un mensaje que dice qué pasó **con el dato que falló**. Esta es la lectura de un monto, de `validacion_cap10.py`:

```
def leer_monto(texto):
    try:
        valor = Decimal(texto.strip())
    except InvalidOperation:
        raise MontoInvalido(f"el monto no es un número: {texto!r}") from None
    if not valor.is_finite():
        raise MontoInvalido(f"el monto no es un número: {texto!r}")
    if valor <= 0:
        raise MontoInvalido(f"el monto debe ser mayor que cero: {valor}")
    return valor
```

Hay dos clases de rechazo en la misma función: el que viene del formato (`doce`, que Python no puede convertir, y `nan`, que `Decimal` acepta como «no es un número» y por eso hay que preguntar `is_finite()`) y el que viene de la regla del negocio (`-5` es un número válido, pero no un gasto). `!r` muestra el dato con sus comillas, y eso hace visible lo que de otra forma no se vería: la cadena vacía aparece como `''`. `06_excepciones_propias.py` prueba las entradas inválidas del registro, y atrapa todas con una sola cláusula, `except ErrorDeGasto`:

```
leer_monto('45.10') -> Decimal('45.10')
MontoInvalido: el monto no es un número: 'doce'
MontoInvalido: el monto no es un número: ''
MontoInvalido: el monto no es un número: '12,50'
MontoInvalido: el monto no es un número: 'nan'
MontoInvalido: el monto debe ser mayor que cero: -5
MontoInvalido: el monto debe ser mayor que cero: 0
CategoriaDesconocida: categoría desconocida: 'regalos'
FechaInvalida: la fecha debe ser AAAA-MM-DD: '2026-02-30'
FechaInvalida: la fecha debe ser AAAA-MM-DD: '08/12/2026'
```

*Diagrama: **Qué excepción lanza cada dato del registro.** Tres filas, una por dato, con cuatro columnas: el dato, la función que lo revisa, la excepción si no sirve y la madre. La fecha pasa por `leer_fecha`; si es `'2026-02-30'` o `'08/12/2026'`, lanza `FechaInvalida`. La categoría pasa por `leer_categoria`; si es `'regalos'`, lanza `CategoriaDesconocida`. El monto pasa por `leer_monto` y puede fallar de dos maneras, las dos con `MontoInvalido`: por el formato (`'doce'`, `''`, `'12,50'`, `'nan'`) o por la regla del negocio (`'-5'`, `'0'`). Las tres excepciones apuntan con una flecha punteada a una caja grande, `ErrorDeGasto`, que dice que un solo `except ErrorDeGasto` atrapa las tres. Abajo, en verde, si los tres datos sirven, `armar_gasto` devuelve el gasto.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/10-excepciones.html#10-diagrama-4))

`armar_gasto` revisa los datos en el mismo orden que el paquete `registro`: fecha, monto y, al final, categoría, y sale la primera excepción que se lance. Los mensajes son los mismos que los del paquete `registro` del proyecto final, en el [capítulo 11](https://aaramirez.github.io/programacion-python/11-proyecto-final.html). Dos detalles del código. El `from None` del primer `raise` oculta la excepción original (`InvalidOperation`, con su mensaje poco claro) para que el rastro muestre solo la que le sirve a quien usa el registro. Lo contrario, `raise MontoInvalido(...) from causa`, **encadena** (*chain*) las dos excepciones y conserva la original como causa, algo útil cuando esa información ayuda a depurar. `07_encadenar.py` lo muestra:

```
def monto_de_la_fila(fila):
    try:
        return float(fila["monto"])
    except ValueError as causa:
        raise MontoInvalido(f"fila {fila['fila']}: el monto no es un número") from causa
```

```
atrapé: MontoInvalido -> fila 3: el monto no es un número
la causa: ValueError -> could not convert string to float: 'doce'
```

Si nadie la atrapa, el rastro muestra las dos, separadas por la línea `The above exception was the direct cause of the following exception`. Y un `raise` sin nada dentro de un `except` vuelve a lanzar la excepción que se estaba tratando: sirve para anotar algo (por ejemplo registrar el error) y dejarla seguir su camino.

Esto cambia lo que puede hacer el programa con un archivo malo. `09_filas_con_problemas.py` lee un CSV (*comma-separated values*, valores separados por comas) con cuatro filas con problemas, atrapa `ErrorDeGasto` en cada fila, anota cuál falló y sigue con las siguientes:

```
3 gastos buenos, 4 filas con problemas
  fila 3: MontoInvalido: el monto no es un número: 'seis'
  fila 5: FechaInvalida: la fecha debe ser AAAA-MM-DD: '2026-02-30'
  fila 6: CategoriaDesconocida: categoría desconocida: 'regalos'
  fila 7: MontoInvalido: el monto debe ser mayor que cero: -3.20
total de los buenos: 61.80
```

En lugar de detenerse en la primera fila mala, el programa avisa del número de fila y del motivo de cada una y procesa las demás: lo que cualquiera preferiría si tiene un archivo de cientos de líneas y una sola con un error de tipeo.

*Diagrama: **Una excepción sube por las funciones hasta que alguien la atrapa.** Tres cajas apiladas, la pila de llamadas: abajo `main` con un `try`/`except ErrorDeGasto`, en medio `armar_gasto` y arriba `leer_monto`, donde ocurre `raise MontoInvalido(...)`. Una flecha naranja sube desde `leer_monto` hacia `armar_gasto` («no tiene `except`: la excepción pasa de largo») y de ahí a `main` («aquí hay un `except ErrorDeGasto`: la atrapa»). Otra flecha, de `main` hacia afuera, muestra qué hace `main`: imprime `Error: el monto no es un número: 'doce'` y sale con código 1. A un lado, en gris, el camino alternativo si nadie atrapa: la excepción llega hasta arriba del todo y el programa termina con el traceback.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/10-excepciones.html#10-diagrama-5))

La última pieza es cómo el registro, desde la terminal, convierte una excepción en un aviso claro. `10_agregar_gasto.py` atrapa `ErrorDeGasto`, escribe `Error: …` en la salida de errores (`sys.stderr`) y termina con **código de salida** (*exit code*) 1, la convención de los programas de terminal para decir «falló» (0 es «todo bien»). Es lo que hace el comando `python -m registro agregar` del proyecto completo:

```
    try:
        gasto = armar_gasto(*argumentos)
    except ErrorDeGasto as e:
        print(f"Error: {e}", file=sys.stderr)
        return 1
```

### Práctica (en la terminal): El registro que falla con un mensaje claro

Vas a correr `10_agregar_gasto.py` con un gasto válido y con tres inválidos, y mirar el código de salida de cada uno. Abre una terminal en la carpeta `gastos`, con el entorno virtual activo.

```
python cap10_excepciones/10_agregar_gasto.py 2026-12-08 Pan comida 2.50
python cap10_excepciones/10_agregar_gasto.py 2026-12-08 Pan regalos 2.50
python cap10_excepciones/10_agregar_gasto.py 2026-12-08 Pan comida 2,50
python cap10_excepciones/10_agregar_gasto.py 2026-02-30 Pan comida 2.50
```

```
# Windows (PowerShell)
echo $LASTEXITCODE

# macOS y Linux
echo $?
```

(En el símbolo del sistema de Windows (CMD, *Command Prompt*) el comando es `echo %ERRORLEVEL%`.)

1. Corre el primer comando y después el comando `echo` de tu sistema para ver el código de salida.
2. Corre el segundo (categoría `regalos`) y vuelve a mirar el código de salida.
3. Corre el tercero (el monto con coma) y el cuarto (el 30 de febrero) y lee cada mensaje.

**Qué observar:** el gasto válido imprime `Listo: Pan (comida) 2.50 USD` y su código de salida es 0. Los otros tres imprimen una sola línea que empieza con `Error:`, sin traceback: `Error: categoría desconocida: 'regalos'`, `Error: el monto no es un número: '2,50'` y `Error: la fecha debe ser AAAA-MM-DD: '2026-02-30'`, y terminan con código 1. Cada excepción propia se convirtió en un mensaje que dice qué dato falló, y quien use el programa desde otro programa puede ver su código de salida.

> **Laboratorio interactivo: Entrada a prueba de errores: escribe montos inválidos y mira qué bloque atrapa cada uno**
>
> El laboratorio corre `registrar(fecha, descripcion, categoria, monto)`, con los cuatro bloques de un `try`: un `except` por cada excepción propia, el `else` y el `finally`. Escribe los datos de un gasto (o toca uno de los ejemplos: `doce`, `12,50`, `nan`, `-5`, `regalos`, `2026-02-30`) y pulsa «Registrar»: Python de verdad corre el programa y el laboratorio ilumina el bloque que se ejecutó, con el mensaje que imprimió. Mira cómo `finally` se ejecuta en todos los casos y cómo `else` solo cuando el gasto es válido.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/10-excepciones.html#10-lab-2

## `with` y los administradores de contexto: limpiar aunque algo falle

Ya usas `with` desde el capítulo 9 sin saber bien qué hace. La respuesta es una combinación de lo que viste: un `with` es un `try`/`finally` empaquetado. Algo se abre al entrar, y algo se cierra al salir, pase lo que pase.

> **Imagínalo así.** Piensa en un cajero que abre la caja al empezar el turno y debe cerrarla al terminar, aunque a la mitad haya tenido que salir corriendo. Una forma de asegurarlo es una regla del local: «quien abre, cierra, y si se va, el gerente cierra por él». `with` es esa regla, escrita en el código: el objeto sabe cómo abrirse y cómo cerrarse, y Python se acuerda de cerrar aunque el cajero salga por una excepción.

Un **administrador de contexto** (*context manager*) es cualquier objeto que sabe hacer eso, con dos métodos: `__enter__`, que corre al entrar al bloque `with` (y cuyo resultado es lo que va después de `as`), y `__exit__`, que corre **siempre** al salir, también si el bloque lanzó una excepción, y recibe los datos de esa excepción. El archivo que devuelve `open` es uno: su `__exit__` lo cierra. `08_con_contexto.py` escribe uno a mano, para ver el mecanismo:

```
class Cuaderno:
    def __init__(self, nombre):
        self.nombre = nombre

    def __enter__(self):
        print(f"abro el cuaderno {self.nombre}")
        return self

    def __exit__(self, tipo, error, traza):
        print(f"cierro el cuaderno {self.nombre}", "(hubo un error)" if tipo else "(todo bien)")
        return False                   # False: el error sigue su camino

with Cuaderno("diciembre"):
    print("anoto un gasto...")
    float("doce")
    print("esta línea no se imprime")
```

```
abro el cuaderno diciembre
anoto un gasto...
cierro el cuaderno diciembre (hubo un error)
atrapado afuera: could not convert string to float: 'doce'
```

(Las dos últimas líneas de la salida salen del programa completo: el `with` está dentro de un `try` que atrapa el `ValueError` y lo muestra.) Fíjate en el orden: el cuaderno se cerró **antes** de que el `except` de afuera atrapara el error, y la línea `esta línea no se imprime` no se imprimió. `__exit__` devuelve `False` para que la excepción siga su camino; si devolviera `True`, la silenciaría, así que hay que hacerlo con mucho cuidado.

Escribir una clase con dos métodos es largo para algo tan común. El módulo `contextlib` trae un atajo con un generador: lo de antes del `yield` hace de `__enter__`, y lo de después, en un `finally`, de `__exit__`:

```
from contextlib import contextmanager

@contextmanager
def caja(nombre):
    print(f"abro la caja {nombre}")
    try:
        yield nombre
    finally:
        print(f"cierro la caja {nombre}")
```

Usarla es idéntico: `with caja("efectivo") as nombre:`. (La línea `@contextmanager` es un **decorador** (*decorator*): una función que envuelve a otra. No hace falta entenderlo para usarlo; copia la forma.) Y `open` sigue la misma regla: el programa lo comprueba con `f.closed`, que da `True` al salir del bloque.

Hay administradores de contexto por todas partes: `open` para archivos, `tempfile.TemporaryDirectory` para una carpeta temporal que se borra sola (la que usa `11_archivo_grande.py` del capítulo 9), `contextlib.suppress` para ignorar una excepción concreta y `pytest.raises` para comprobar en una prueba que algo lanza la excepción esperada. La idea llegó en Python 2.5 con el [PEP 343](https://peps.python.org/pep-0343/) (*Python Enhancement Proposal*, propuesta de mejora de Python).

*Diagrama: **Lo que Python hace con un `with`.** Una línea de tiempo de izquierda a derecha con cuatro momentos. Primero, `with Cuaderno("diciembre") as c:` llama a `__enter__`, que imprime «abro el cuaderno» y devuelve `self`, que queda guardado en `c`. Segundo, el cuerpo del bloque corre. Tercero, el cuerpo termina de una de dos maneras: por un camino verde, sin error, o por un camino naranja, con una excepción. Cuarto, los dos caminos convergen en `__exit__`, que imprime «cierro el cuaderno» y recibe `tipo`, `error` y `traza` si hubo excepción (o `None` si no). Debajo, la equivalencia con el código largo: un `try:` con el cuerpo y un `finally:` que llama a `__exit__`.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/10-excepciones.html#10-diagrama-6))

## Otras formas de manejar errores: el patrón Result está en Ingeniería de software

Las excepciones son la forma de Python, pero no la única que existe. En otros lenguajes y en algunos estilos de Python, una función no lanza nada: **devuelve** o un resultado o un error (un valor que representa cada caso), y quien llama revisa cuál recibió. Es el **patrón Result** (*resultado*), y sus ventajas, sus costos y cuándo conviene sobre las excepciones están en [Ingeniería de software, capítulo 7](https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html), junto con cómo organizar el manejo de errores en una aplicación grande: qué se registra, qué se le muestra a quien usa el programa y qué se reintenta.

### En otros lenguajes

El mismo `try`, el mismo `finally` y una excepción propia con herencia, en JavaScript. Allí `throw` lanza, `catch` atrapa y `class … extends Error` crea la propia. No hay un `else` en el `try` ni un administrador de contexto como el `with` de Python (JavaScript tiene una sentencia `with`, pero hace otra cosa): lo que se usa para limpiar es `finally`.

```
class ErrorDeGasto extends Error {}
class MontoInvalido extends ErrorDeGasto {}

function leerMonto(texto) {
  const monto = Number(texto);
  if (texto.trim() === "" || Number.isNaN(monto)) throw new MontoInvalido(`el monto no es un número: '${texto}'`);
  if (monto <= 0) throw new MontoInvalido(`el monto debe ser mayor que cero: ${monto}`);
  return monto;
}

try {
  leerMonto("doce");
} catch (e) {
  if (e instanceof ErrorDeGasto) console.log(`${e.constructor.name}: ${e.message}`);
  else throw e;
} finally {
  console.log("fin del intento");
}
// MontoInvalido: el monto no es un número: 'doce'
// fin del intento
```

Hay una diferencia que conviene notar: en JavaScript un `catch` atrapa **todo** lo que se lance, y quien quiere atrapar solo un tipo tiene que preguntar con `instanceof` y volver a lanzar con `throw e` lo demás. En Python, el `except` ya filtra por clase, y lo que no nombras sigue su camino sin código extra.

> **En la práctica.** **Cada biblioteca seria trae su propia clase madre.** El patrón del registro, una `ErrorDeGasto` de la que cuelgan las demás, es el que usan las bibliotecas de Python. El módulo `json` (de JSON, *JavaScript Object Notation*, el formato del capítulo 9), por ejemplo, lanza `JSONDecodeError` cuando un texto no es JSON válido, y esa clase es hija de `ValueError`, así que un `except ValueError` también la atrapa. La base de datos `sqlite3` de la biblioteca estándar cuelga todos sus errores de `sqlite3.Error`, y la biblioteca de peticiones web `requests` lo hace de `RequestException`. Por eso, cuando uses una biblioteca nueva, lo primero que se mira en su documentación es su excepción madre: atrapar esa clase es atrapar «cualquier problema de esta biblioteca» sin esconder los errores de tu propio programa. Y en un programa que corre en un servidor, el `except` de más arriba suele hacer una sola cosa: escribir el error completo, con su traceback, en un registro (*log*), con el módulo `logging`, para que quien lo mantiene lo encuentre después.

## Lo que te llevas

**Fallar con un mensaje claro en el lugar donde se detecta el problema.** Una excepción es un objeto que sube por las funciones hasta que alguien la atrapa; si llega arriba, el programa termina con su traceback. El nombre de la clase dice qué clase de problema fue (`ValueError`, `KeyError`, `FileNotFoundError`). `try` vigila poco código; `except Clase` trata el error esperado; `else` corre si todo salió bien; `finally` corre siempre. Las excepciones forman un árbol, y un `except` atrapa la clase y todas sus hijas: por eso se atrapa la clase más precisa posible, se ordena de lo específico a lo general y no se usa `except Exception: pass`, que esconde los errores del propio programa. `raise` lanza, y las excepciones propias (`ErrorDeGasto` y sus hijas `MontoInvalido`, `CategoriaDesconocida` y `FechaInvalida`) le ponen a cada regla del registro un nombre y un mensaje que dice qué dato falló. Un `with` es un `try`/`finally` empaquetado: lo que abre, lo cierra aunque falle. En el capítulo siguiente todo se junta: el registro completo, con sus módulos, su entorno, sus archivos, estas excepciones y sus pruebas.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre `except ValueError` y `except Exception`?**
  Respuesta: `except ValueError` atrapa solo esa clase y sus hijas; `except Exception` atrapa casi cualquier error, incluidos los del propio programa (un nombre mal escrito, por ejemplo), y los esconde. Se prefiere la clase más precisa.
- **En un `try` con `except`, `else` y `finally`, ¿cuál corre cuando no hubo ninguna excepción?**
  Respuesta: El `else` y el `finally`, en ese orden. El `except` se salta. Cuando hay una excepción atrapada corren el `except` y el `finally`, y el `else` se salta.
- **¿Por qué `except Exception` antes de `except ValueError` es un error de diseño?**
  Respuesta: Porque `ValueError` es hija de `Exception`: el primer `except` ya atrapó todo y el segundo nunca se ejecuta. Gana la primera cláusula que coincide, así que se ordena de lo específico a lo general.
- **¿Para qué sirve crear `ErrorDeGasto` si ya existen `MontoInvalido`, `CategoriaDesconocida` y `FechaInvalida`?**
  Respuesta: Es la madre de las tres: quien llama puede atrapar una sola clase (`ErrorDeGasto`) para tratar cualquier problema de un gasto, o la hija exacta si le interesa distinguir.
- **¿Qué hace `raise MontoInvalido(...) from None` y cuándo conviene?**
  Respuesta: Lanza la excepción propia ocultando la excepción original que la causó. Conviene cuando la original (aquí `InvalidOperation`) tiene un mensaje confuso y no ayuda a quien usa el registro. Con `from causa`, en cambio, se conserva y el rastro muestra las dos.
- **¿Qué garantiza un `with open(...)` que no garantiza un `open` sin `with`?**
  Respuesta: Que el archivo se cierra al salir del bloque aunque el código de adentro lance una excepción. Sin `with`, hay que acordarse de cerrarlo y hacerlo también en el camino del error.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo usa la terminal el código de salida de un programa para encadenar órdenes con `&&` y `||`?
   Pista: busca «bash && || exit status».
2. ¿Qué es una señal (*signal*) como la que envía Ctrl+C, y por qué en Python llega como `KeyboardInterrupt`?
   Pista: busca «Python KeyboardInterrupt signal SIGINT».
3. ¿Qué son `ExceptionGroup` y `except*`, que llegaron en Python 3.11?
   Pista: busca «PEP 654 ExceptionGroup».
4. ¿Cómo se usa el módulo `logging` para guardar un error con su traceback en lugar de imprimirlo?
   Pista: busca «logging.exception Python».
5. ¿Qué hace `sys.exit(1)` por dentro? ¿Por qué lanza `SystemExit` y por qué un `except Exception` no lo atrapa?
   Pista: busca «Python sys.exit SystemExit».

## Para saber más

### Para saber más

- [Errores y excepciones](https://docs.python.org/es/3/tutorial/errors.html) · el capítulo del tutorial oficial sobre try, except, raise, excepciones propias y finally, en español
- [Excepciones incorporadas](https://docs.python.org/es/3/library/exceptions.html) · la lista completa de clases de excepción de Python con su jerarquía, en español
- [contextlib: utilidades para contextos de with](https://docs.python.org/es/3/library/contextlib.html) · contextmanager, suppress y otras herramientas, en español
- [PEP 343: la sentencia with](https://peps.python.org/pep-0343/) · el documento que la propuso, con el protocolo __enter__ y __exit__, en inglés
- [El módulo traceback](https://docs.python.org/es/3/library/traceback.html) · cómo obtener y mostrar un rastro desde el propio programa, en español

---

# Proyecto final: el registro de gastos completo

*Todo el curso fue armando un mismo programa por partes: una lista de montos, un diccionario de totales, un generador, una clase, un archivo, una excepción. En este capítulo lo recorres entero y ya junto: qué debe hacer, cómo se reparte en módulos, cómo lee y guarda sus gastos, qué reportes da, qué errores maneja y qué pruebas lo cuidan. Lo corres en la página y en tu terminal, le cambias un requisito para ver qué pruebas avisan y aprendes a pedirle ayuda a un asistente de inteligencia artificial sin dejar de revisar lo que te propone.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/programacion-python/11-proyecto-final.html.

Este capítulo no enseña una herramienta nueva de Python: junta las que ya tienes. El problema del registro de gastos es el que traías desde el principio, tener a la mano cuánto gastaste, en qué y en qué mes, y que esos datos sigan ahí mañana. El programa que lo resuelve ya está escrito y probado en la carpeta `gastos/` que descargaste: el paquete `registro/`. Aquí lo lees de principio a fin, y cada parte te manda al capítulo donde la aprendiste.

## El enunciado: qué debe hacer el programa

Un programa de verdad empieza por un enunciado: qué recibe, qué entrega y qué hace cuando algo sale mal. El del registro cabe en una tabla. Se usa desde la terminal con `python -m registro` seguido de una orden:

| Orden | Qué hace | Lo que imprime con los 12 gastos del curso |
|---|---|---|
| `total` | Cuenta los gastos y los suma | `12 gastos, total 275,99 USD` |
| `categorias` | Total de cada categoría, de la que más gasta a la que menos | una tabla de cinco filas |
| `meses` | Total de cada mes, en orden de fecha | una tabla de dos filas |
| `agregar` | Valida un gasto nuevo, lo suma y guarda el archivo | `Agregado: Pan (comida) 2,50 USD` |

Los datos viven en `datos/gastos.csv`, un archivo **CSV** (*Comma-Separated Values*, valores separados por comas): texto con una fila por gasto y cuatro columnas: fecha, descripción, categoría y monto. Son 12 gastos inventados de noviembre y diciembre de 2026, en dólares (USD):

```
fecha,descripcion,categoria,monto
2026-11-03,Mercado,comida,42.30
2026-11-05,Pase de bus del mes,transporte,25.00
…
2026-12-07,Café,comida,3.20
```

Y las reglas, que son lo que distingue un programa de un ejercicio:

- El **monto** es un número mayor que cero. Se guarda como `Decimal`, no como `float`, porque con dinero no se aceptan errores de redondeo (el capítulo 2 muestra por qué `42.30 + 38.65` da `80.94999999999999`).
- La **categoría** es una de cinco: `comida`, `transporte`, `casa`, `salud` u `ocio`.
- La **fecha** se escribe `AAAA-MM-DD` y tiene que existir: el 30 de febrero no.
- Si un dato no sirve, el programa **no se cae**: imprime `Error:` y el motivo en la salida de errores, termina con **código de salida** (*exit code*) 1 y deja el archivo como estaba. El código de salida es el número con que un programa le dice al sistema cómo le fue: 0 es «bien», cualquier otro número es «algo falló».
- Si el archivo todavía no existe, se parte de cero gastos.

Los números se calculan con `Decimal` y se les da formato solo al final, al imprimir: «275,99 USD», con coma decimal y punto de miles. Es el patrón del capítulo 2, separar los datos de su presentación.

## La estructura de carpetas, los módulos y el entorno virtual

> **Imagínalo así.** Piensa en la cocina de un restaurante. El pedido llega a una ventanilla (la terminal), donde alguien lo entiende y lo reparte. La despensa guarda y entrega los ingredientes (el archivo). La carta define qué es un plato válido y qué no se sirve (las reglas del gasto). Otra estación arma el plato final con su presentación (los reportes). Nadie cocina en la ventanilla, y nadie atiende pedidos en la despensa: cada estación hace una sola cosa, y por eso el cocinero nuevo sabe dónde mirar cuando algo sale mal.

El paquete `registro/` se reparte igual, en un archivo por responsabilidad (capítulo 7). Esta es la carpeta del proyecto y quién importa a quién:

*Diagrama: **El mapa del proyecto.** A la izquierda, las carpetas de `gastos/`. A la derecha, las importaciones del paquete: una flecha apunta hacia lo que se importa. `__main__.py` (la terminal) usa a `almacen.py` y a `reportes.py`; los dos usan a `modelo.py`, donde vive el tipo `Gasto`; y `modelo.py` usa a `errores.py`, la base, que no importa a nadie. `almacen.py` es el único que toca el archivo de datos. `__init__.py` reúne los nombres para poder escribir `from registro import …`, y las pruebas importan por ahí.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/11-proyecto-final.html#11-diagrama-1))

Puedes pedirle a Python que lo confirme. El programa `01_mapa_del_paquete.py` de la carpeta `cap11_proyecto_final/` lee los seis archivos y busca sus `from .algo import`. Es un programa corto: no necesita importar el paquete, solo mirarlo.

```
import re
from pathlib import Path

PAQUETE = Path(__file__).resolve().parent.parent / "registro"

for archivo in sorted(PAQUETE.glob("*.py")):
    importa = re.findall(r"^from \.(\w+) import", archivo.read_text(encoding="utf-8"), flags=re.MULTILINE)
    print(f"{archivo.name:<13} importa de: {', '.join(importa) if importa else '(nadie del paquete)'}")
```

```
__init__.py   importa de: almacen, errores, modelo, reportes
__main__.py   importa de: almacen, errores, modelo, reportes
almacen.py    importa de: modelo
errores.py    importa de: (nadie del paquete)
modelo.py     importa de: errores
reportes.py   importa de: modelo
```

Dos cosas se ven en ese resultado. `errores.py` no depende de nadie: puedes cambiar cualquier otro archivo sin romperlo. Y ninguna flecha vuelve hacia arriba, así que no hay importaciones circulares (capítulo 7): la dependencia va en un solo sentido, de la terminal hacia las reglas.

El archivo `registro/__init__.py` es el que arma la «puerta de entrada». Trae los nombres públicos de cada módulo y los lista en `__all__`, la lista de nombres que el paquete declara como su interfaz pública (lo que entra con `from registro import *` y lo que las herramientas muestran). Aquí van sus cuatro primeras líneas, las importaciones:

```
from .almacen import guardar_csv, guardar_json, leer_csv, leer_gastos, leer_json
from .errores import CategoriaDesconocida, ErrorDeGasto, FechaInvalida, MontoInvalido
from .modelo import CATEGORIAS, Gasto
from .reportes import del_mes, formatear, por_categoria, por_mes, total
```

Gracias a eso, otro programa escribe `from registro import Gasto, leer_csv, por_categoria` sin saber en qué archivo vive cada cosa. Si mañana mueves `leer_csv` de lugar, solo cambia esa línea del `__init__.py`.

El **entorno virtual** (*virtual environment*) es la carpeta `.venv/` que creas tú (capítulo 8). No viaja en el zip ni se sube a Git: cada persona hace el suyo. Lo que sí viaja es `requirements.txt`, con una sola línea, `pytest==9.2.0`. Fíjate en lo que eso dice: el paquete `registro/` usa **solo la biblioteca estándar**; la única dependencia externa es la herramienta de pruebas. Se prepara una vez, con el comando de tu sistema:

```
# Windows
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Con el entorno activo, `python` es el de ese entorno. Desde aquí, todos los comandos del capítulo se escriben con `python`.

## Leer los gastos del archivo y guardarlos cuando cambian

Todo lo que toca el archivo está en `almacen.py`, y por eso el resto del programa no sabe nada de `open`, de comas ni de codificaciones. Tiene dos maneras de leer, y la diferencia es la del capítulo 5:

```
def leer_gastos(ruta: Path) -> Iterator[Gasto]:
    """Produce los gastos del CSV de a uno, sin cargar el archivo entero (un generador)."""
    with open(ruta, encoding="utf-8", newline="") as f:
        for fila in csv.DictReader(f):
            yield Gasto.desde_texto(fila["fecha"], fila["descripcion"], fila["categoria"], fila["monto"])

def leer_csv(ruta: Path) -> list[Gasto]:
    """Todos los gastos del CSV en una lista. Si el archivo no existe, la lista está vacía."""
    if not Path(ruta).exists():
        return []
    return list(leer_gastos(ruta))
```

`leer_gastos` es un **generador** (*generator*): abre el archivo, lee una fila, la convierte en un `Gasto` con `desde_texto` y la entrega con `yield`; la siguiente fila no se lee hasta que alguien la pida. `leer_csv` lo único que hace es pedirlas todas y juntarlas en una lista, que es lo que necesita el programa cuando va a usar los datos más de una vez. Fíjate también en dos decisiones del capítulo 9: la codificación está escrita (`encoding="utf-8"`; **UTF-8** (*Unicode Transformation Format*, de 8 bits) es la codificación que representa todos los caracteres, y así «Café» es igual en Windows, macOS y Linux) y el archivo ausente no es un error, es una lista vacía.

Guardar es el camino inverso. Cada gasto vuelve a ser una fila de texto, con la fecha escrita `AAAA-MM-DD` (el formato **ISO 8601**, el estándar internacional de fechas) y el monto como texto exacto:

```
def guardar_csv(ruta: Path, gastos: list[Gasto]) -> None:
    with open(ruta, "w", encoding="utf-8", newline="") as f:
        w = csv.writer(f)
        w.writerow(CAMPOS)
        for g in gastos:
            w.writerow([g.fecha.isoformat(), g.descripcion, g.categoria, str(g.monto)])
```

El programa guarda **cada vez que cambia algo**, y no «al salir»: la orden `agregar` lee el archivo, suma el gasto y reescribe el archivo completo antes de terminar. Así no hay un momento del programa en que los datos dependan de que alguien cierre bien. Tiene un costo que conviene conocer: el modo `"w"` vacía el archivo al abrirlo, así que si el computador se apaga justo en medio de la escritura, el archivo puede quedar a medias. Los programas que no pueden permitirse eso escriben en un archivo temporal y lo renombran al terminar. Para un registro personal, lo de aquí alcanza.

El módulo también guarda y lee JSON (`guardar_json` y `leer_json`), con el monto escrito como texto porque JSON no tiene `Decimal`. Todo se puede comprobar con una **prueba de ida y vuelta** (*round trip*): guardar, volver a leer y comprobar que lo que vuelve es igual a lo que salió. El programa `02_leer_y_guardar.py` lo hace en una carpeta temporal, para no tocar tus datos:

```
gastos = leer_csv(ARCHIVO)
print("En la lista:", len(gastos), "gastos")

gastos.append(Gasto.desde_texto("2026-12-08", "Pan", "comida", "2.50"))
with tempfile.TemporaryDirectory() as carpeta:
    copia = Path(carpeta) / "mis-gastos.csv"
    guardar_csv(copia, gastos)
    print("Guardado y leído de nuevo:", len(leer_csv(copia)), "gastos")
    print("Última línea del archivo:", copia.read_text(encoding="utf-8").splitlines()[-1])
```

```
En la lista: 12 gastos
Guardado y leído de nuevo: 13 gastos
Última línea del archivo: 2026-12-08,Pan,comida,2.50
```

El programa completo (con el generador, el JSON y el archivo que no existe) imprime además `El JSON vuelve igual: True` y `Archivo que no existe: []`.

## Reportes: total por categoría y por mes, con generadores

Los reportes están en `reportes.py` y son funciones chicas que se encadenan. Primero, el reporte más sencillo, `total`, que acepta cualquier colección o generador de gastos:

```
def total(gastos: Iterable[Gasto]) -> Decimal:
    return sum((g.monto for g in gastos), Decimal("0"))

def del_mes(gastos: Iterable[Gasto], mes: str) -> Iterator[Gasto]:
    """Solo los gastos de un mes ('2026-12'), de a uno."""
    return (g for g in gastos if g.mes == mes)
```

`del_mes` es una **expresión generadora** (*generator expression*): no hace ningún trabajo hasta que alguien le pide gastos. Por eso se pueden unir las tres etapas sin ninguna lista en el medio: `total(del_mes(leer_gastos(ruta), "2026-12"))`. El archivo se lee de a una fila, cada fila pasa o no el filtro y el monto se suma al acumulado y se olvida.

*Diagrama: **La tubería de generadores del reporte de diciembre.** Cada etapa le pide a la anterior el siguiente gasto. Arriba, el recorrido completo: archivo, `leer_gastos`, `del_mes`, `total` y `formatear`. Abajo, dos gastos de ejemplo: el de noviembre se descarta en `del_mes` y nunca llega a `total`; el de diciembre pasa y se acumula. En ningún momento están los 12 gastos a la vez en memoria.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/11-proyecto-final.html#11-diagrama-3))

El programa `03_reportes.py` lo ejecuta, y enseña de paso la trampa de los generadores del capítulo 5, que se gastan al recorrerlos:

```
diciembre = del_mes(leer_gastos(ARCHIVO), "2026-12")  # dos generadores encadenados: todavía no leyó nada
print("Tipo:", type(diciembre).__name__)
print("Los gastos de diciembre suman", formatear(total(diciembre)))
print("Un generador se gasta: la segunda vez suma", formatear(total(diciembre)))
```

```
Tipo: generator
Los gastos de diciembre suman 87,40 USD
Un generador se gasta: la segunda vez suma 0,00 USD
```

Ese «0,00 USD» no es un error de `total`: el generador ya entregó todo y no le queda nada. Por eso el `main` de la terminal, que usa los mismos datos varias veces (`len(gastos)` para contar y `total(gastos)` para sumar; `len` ni siquiera funciona con un generador), los carga en una lista con `leer_csv`. Regla práctica: generador cuando los datos se recorren **una vez**, lista cuando se necesitan **varias veces**.

Los reportes por categoría y por mes agrupan con un diccionario que arranca en cero, `defaultdict(Decimal)` (capítulo 4), y ordenan al final:

```
def por_categoria(gastos: Iterable[Gasto]) -> dict[str, Decimal]:
    """El total de cada categoría, de la que más gasta a la que menos."""
    totales: defaultdict[str, Decimal] = defaultdict(Decimal)
    for g in gastos:
        totales[g.categoria] += g.monto
    return dict(sorted(totales.items(), key=lambda par: par[1], reverse=True))
```

`por_mes` es igual, pero ordena por la clave (`"2026-11"` antes que `"2026-12"`, porque el formato ISO ordena bien como texto). Con los 12 gastos del curso:

```
comida          129,25 USD
casa             75,94 USD
transporte       31,40 USD
ocio             30,50 USD
salud             8,90 USD

2026-11         188,59 USD
2026-12          87,40 USD
```

Y el formato, siempre al final. `formatear` convierte `Decimal("1234.5")` en `1.234,50 USD`: pide a Python el formato inglés (`f"{monto:,.2f}"` da `1,234.50`) y cambia las comas por puntos y los puntos por comas con un carácter provisional en el medio, porque hacerlo en un solo paso borraría uno de los dos.

## Las excepciones que hay que manejar

El capítulo 10 enseñó a crear excepciones propias; este es el sitio donde se usan. En `errores.py` hay una madre y tres hijas, y nada más: cada una es una clase con su nombre y una línea de explicación.

*Diagrama: **Las excepciones del registro.** A la izquierda, la jerarquía: `ErrorDeGasto` hereda de `Exception` y tiene tres hijas, `MontoInvalido`, `CategoriaDesconocida` y `FechaInvalida`. `FileNotFoundError` viene con Python y es de otra familia. A la derecha, el `try` de `main()` con sus dos `except`, ambos con `return 1`, y los cuatro mensajes reales que producen las hijas.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/11-proyecto-final.html#11-diagrama-4))

Quien las **lanza** es `modelo.py`, en el punto exacto donde se descubre el problema. `Gasto.desde_texto` recibe los cuatro textos que llegan de un archivo o de la terminal y los convierte; cada paso que puede fallar tiene su excepción:

```
@classmethod
def desde_texto(cls, fecha: str, descripcion: str, categoria: str, monto: str) -> "Gasto":
    """Arma un gasto con los cuatro textos que llegan de un archivo o de la terminal."""
    try:
        dia = date.fromisoformat(fecha.strip())
    except ValueError:
        raise FechaInvalida(f"la fecha debe ser AAAA-MM-DD: {fecha!r}") from None
    try:
        valor = Decimal(monto.strip())
    except InvalidOperation:
        raise MontoInvalido(f"el monto no es un número: {monto!r}") from None
    if not valor.is_finite():
        raise MontoInvalido(f"el monto no es un número: {monto!r}")
    return cls(dia, descripcion.strip(), categoria.strip().lower(), valor)
```

Hay tres detalles de oficio. El primero: `from None` esconde el error original de Python (`ValueError`, `InvalidOperation`) para que quien use el programa vea el mensaje del registro y no dos tracebacks encadenados. El segundo: `Decimal("nan")` **no** da error al convertirse, porque «no es un número» es un valor válido para `Decimal`, y por eso `is_finite()` lo rechaza a mano; lo mismo pasa con `"Infinity"`. El tercero: las reglas del negocio (monto mayor que cero, categoría conocida) no están ahí, sino en `__post_init__` de la clase `Gasto`, de modo que se cumplen **siempre**, aunque alguien arme un `Gasto(...)` directamente, sin pasar por el texto.

Quien las **atrapa** es `__main__.py`, que es el borde del programa, el lugar donde hay algo útil que hacer con un error: avisarle a la persona y terminar con código 1.

```
except ErrorDeGasto as e:
    print(f"Error: {e}", file=sys.stderr)
    return 1
except FileNotFoundError as e:
    print(f"Error: no encuentro el archivo {e.filename}", file=sys.stderr)
    return 1
```

Un solo `except ErrorDeGasto` atrapa a las tres hijas, que es para lo que sirve la clase madre (capítulo 10). `FileNotFoundError` necesita el suyo porque es de otra familia. Y el mensaje va a `sys.stderr`, la **salida de errores** (*standard error*): es un segundo canal de la terminal, distinto del normal, para que un programa que lea la salida de `total` no mezcle los resultados con los avisos.

¿Cuándo ocurre `FileNotFoundError` si `leer_csv` ya devuelve una lista vacía cuando el archivo no existe? Cuando se intenta **guardar** en una carpeta que no existe: `guardar_csv` no puede crear la carpeta. Y este es el flujo completo de la orden `agregar`, con cada lugar donde puede fallar:

*Diagrama: **El flujo de `python -m registro agregar`.** De arriba abajo: `argparse` separa los argumentos (si falta uno, sale con código 2 sin pasar por el registro), `leer_csv` trae la lista, `Gasto.desde_texto` arma el gasto y, si algo no sirve, el `except ErrorDeGasto` imprime el error y devuelve 1 **antes** de guardar: el archivo queda intacto. Si sirve, se agrega a la lista, `guardar_csv` reescribe el archivo (y si no hay carpeta, el segundo `except`) y el programa imprime `Agregado:` y devuelve 0.* ([ver el diagrama](https://aaramirez.github.io/programacion-python/11-proyecto-final.html#11-diagrama-2))

Mira lo que hace el programa `04_errores_del_registro.py` con las entradas inválidas del curso, que atrapa con un único `except ErrorDeGasto`:

```
for fecha, descripcion, categoria, monto in ENTRADAS:
    try:
        gasto = Gasto.desde_texto(fecha, descripcion, categoria, monto)
    except ErrorDeGasto as error:
        print(f"{type(error).__name__}: {error}")
    else:
        print(f"Se puede guardar: {gasto.descripcion} {formatear(gasto.monto)}")
```

```
Se puede guardar: Pan 2,50 USD
MontoInvalido: el monto no es un número: 'doce'
MontoInvalido: el monto no es un número: ''
MontoInvalido: el monto no es un número: '12,50'
MontoInvalido: el monto no es un número: 'nan'
MontoInvalido: el monto debe ser mayor que cero: -5
MontoInvalido: el monto debe ser mayor que cero: 0
CategoriaDesconocida: categoría desconocida: 'regalos'
FechaInvalida: la fecha debe ser AAAA-MM-DD: '2026-02-30'
FechaInvalida: la fecha debe ser AAAA-MM-DD: '08/12/2026'
```

### Práctica (en la terminal): Provoca cada error y mira cómo sale

Con el proyecto `gastos` en una terminal con el entorno virtual activo, corre el programa de las entradas inválidas. Después haz lo mismo desde la orden `agregar`, pero sobre una **copia** del archivo, para no cambiar los datos del curso (las pruebas esperan los 12 gastos).

```
# Windows
copy datos\gastos.csv mis-gastos.csv

# macOS y Linux
cp datos/gastos.csv mis-gastos.csv
```

```
python cap11_proyecto_final/04_errores_del_registro.py
python -m registro --archivo mis-gastos.csv agregar 2026-12-08 "Pan" comida doce
python -m registro --archivo mis-gastos.csv agregar 2026-02-30 "Pan" comida 2.50
python -m registro --archivo mis-gastos.csv agregar 2026-12-08 "Flores" regalos 10
python -m registro --archivo mis-gastos.csv total
```

1. Lee los diez resultados del primer programa y cuenta cuántos son `MontoInvalido`.
2. En cada orden `agregar`, mira qué empieza el mensaje y si el programa mostró un traceback.
3. Después de los tres errores, corre `total`.
4. Vuelve a correr la tercera orden, pero con el error redirigido a la nada: agrega `2>/dev/null` al final en macOS y Linux, o `2>$null` en PowerShell.
5. Mira el código de salida de la última orden: `echo $?` en macOS y Linux, `echo $LASTEXITCODE` en PowerShell.

**Qué observar:** seis de los diez resultados son `MontoInvalido` (cuatro por «no es un número» y dos por «mayor que cero»). Cada error de `agregar` empieza con `Error:`, sin traceback, y `total` sigue diciendo `12 gastos, total 275,99 USD`: ningún gasto inválido llegó al archivo. En el paso 4 no aparece nada en pantalla, porque el mensaje viaja por la salida de errores y la redirigiste. Y el código de salida es `1`.

Cuando termines, borra la copia (`del mis-gastos.csv` en Windows, `rm mis-gastos.csv` en macOS y Linux).

El manejo de errores del registro tiene huecos, y conviene conocerlos antes de presumir de él. Si el CSV tiene una columna de menos, o si lo guardó Excel como «CSV UTF-8» (que le pone una marca invisible al principio, el *BOM*, *byte order mark*, marca de orden de bytes, del capítulo 9, y hace que la primera columna no se llame `fecha`), el programa falla con un `KeyError` sin explicación. Y cuando una fila trae un dato malo, el mensaje dice cuál es el dato, pero no en qué fila está. Más adelante en este capítulo se los das a un asistente para que los arregle.

## Las pruebas con pytest que lo cuidan

Una **prueba** (*test*) es un programa que usa tu programa y comprueba que dé lo esperado. Si cambias una línea hoy y mañana algo se rompe, la prueba avisa en segundos y antes de que lo vea otra persona (la primera prueba y por qué importan están en [Fundamentos de programación](https://aaramirez.github.io/fundamentos-programacion/13-primera-prueba.html)). El registro usa **pytest**, una de las herramientas de pruebas más usadas de Python, que instala `requirements.txt`.

El proyecto tiene 24 pruebas, repartidas en cuatro archivos de `tests/`, uno por cada parte que cuidan:

*Diagrama: **Qué cuida cada archivo de pruebas, y el ciclo de un cambio de requisito.** A la izquierda, los cuatro archivos y las partes del paquete que prueban: 12 pruebas para `modelo.py` y `errores.py`, 5 para `almacen.py`, 5 para `reportes.py` y 2 para `__main__.py`. A la derecha, los tres pasos al cambiar un requisito: rojo (escribir la prueba y ver que falla), verde (cambiar el código lo mínimo) y revisar (correr todas, por si algo que ya funcionaba dejó de funcionar).* ([ver el diagrama](https://aaramirez.github.io/programacion-python/11-proyecto-final.html#11-diagrama-5))

Una prueba es una función cuyo nombre empieza con `test_` y que usa `assert` (**aserción**, *assertion*: «afirmo que esto es verdad»). Si la afirmación es falsa, la prueba falla. Mira dos del archivo `test_modelo.py`:

```
def test_la_categoria_se_limpia():
    assert Gasto.desde_texto("2026-12-07", "Café", " Comida ", "3.20").categoria == "comida"

@pytest.mark.parametrize("monto", ["doce", "", "12,50", "nan", "-5", "0"])
def test_montos_invalidos(monto):
    with pytest.raises(MontoInvalido):
        Gasto.desde_texto("2026-12-08", "Pan", "comida", monto)
```

La segunda usa dos herramientas de pytest. `@pytest.mark.parametrize` **parametriza** (*parametrize*) la prueba: la repite una vez por cada valor de la lista, y cada repetición cuenta como una prueba aparte (por eso `test_modelo.py` tiene 12 pruebas con solo 5 funciones). Y `pytest.raises(MontoInvalido)` afirma lo contrario de lo habitual: que el código **sí** lance esa excepción. Una excepción que debe ocurrir es parte del comportamiento, y también se prueba.

Para el archivo y la terminal, `test_principal.py` usa dos **fixtures** (*fixtures*, accesorios que pytest entrega a la prueba cuando la pide por su nombre): `tmp_path`, una carpeta temporal que se borra sola, y `capsys`, que captura lo que el programa imprime para poder compararlo.

```
def test_total(capsys):
    assert main(["--archivo", str(DATOS), "total"]) == 0
    assert capsys.readouterr().out == "12 gastos, total 275,99 USD\n"
```

Fíjate que llaman a `main(...)` con una lista de argumentos, sin abrir ninguna terminal: por eso `main` recibe `argv` (*argument vector*, la lista de argumentos que llegan de la terminal) como parámetro y devuelve un código en lugar de llamar a `sys.exit` por su cuenta. Un programa diseñado así se puede probar.

Pero 24 pruebas no cubren todo. Ninguna mira qué pasa si el archivo no existe. Esa es una oportunidad de agregar una: el archivo `test_cap11_archivo_ausente.py`, de la carpeta de este capítulo, tiene dos pruebas nuevas para los dos casos de la sección anterior.

```
def test_total_sin_archivo_da_cero(tmp_path, capsys):
    assert main(["--archivo", str(tmp_path / "no-existe.csv"), "total"]) == 0
    assert capsys.readouterr().out == "0 gastos, total 0,00 USD\n"

def test_agregar_en_una_carpeta_que_no_existe(tmp_path, capsys):
    ruta = tmp_path / "carpeta-que-no-existe" / "gastos.csv"
    assert main(["--archivo", str(ruta), "agregar", "2026-12-08", "Pan", "comida", "2.50"]) == 1
    assert "Error: no encuentro el archivo" in capsys.readouterr().err
```

La segunda no compara el mensaje entero, solo el principio: la ruta que sigue cambia según el sistema (`\` en Windows, `/` en los demás) y una prueba que depende del sistema falla donde no debe.

### Práctica (en la terminal): Corre las pruebas y lee un fallo

Con el entorno virtual activo, en la raíz del proyecto `gastos`, corre las 24 pruebas del paquete, mira una a una las de `test_modelo.py` y después las del cambio de requisito «sin clasificar», que fallan a propósito.

```
python -m pytest tests
python -m pytest -vv tests/test_modelo.py
python -m pytest cap11_proyecto_final/test_cap11_archivo_ausente.py
python -m pytest cap11_proyecto_final/rojo_sin_clasificar.py
```

1. En el segundo comando, cuenta cuántas líneas dicen `PASSED` y busca las que llevan un valor entre corchetes.
2. En el cuarto, lee el resumen del final: qué pruebas fallaron y cuáles pasaron.
3. Sube hasta el primer fallo y encuentra la línea que empieza con `E`.

**Qué observar:** el primer comando termina con `24 passed`. El segundo muestra 12 líneas `PASSED`, y seis de ellas son la misma prueba repetida con `[doce]`, `[]`, `[12,50]`, `[nan]`, `[-5]` y `[0]`: es la parametrización. (Hace falta `-vv`: el `pytest.ini` del proyecto ya trae un `-q`, y un solo `-v` lo cancela.) El tercero da `2 passed`. El cuarto da `2 failed, 1 passed`: falla la prueba de la categoría vacía y la del reporte; pasa la de «regalos sigue siendo error», que ya se cumple. La línea `E` dice `registro.errores.CategoriaDesconocida: categoría desconocida: ''`: el registro todavía rechaza una categoría vacía.

### Cambia un requisito y mira qué pruebas avisan

Un día aparece un requisito nuevo: «los gastos que lleguen sin categoría no deben rechazarse; se guardan como *sin clasificar*». Las pruebas sirven para hacer ese cambio sin miedo, siguiendo el ciclo de la figura: primero se escribe la prueba (rojo), después se cambia el código (verde) y al final se corren **todas**, para ver si alguna de las que ya había avisa. Una prueba vieja que se pone en rojo tras un cambio es información valiosa: o rompiste algo que funcionaba, o el requisito cambió el comportamiento y esa prueba hay que actualizarla, y eso es una decisión que se toma a conciencia y no para que el rojo desaparezca. En el laboratorio pruebas tres formas distintas de hacer el cambio y miras cuáles pruebas reaccionan.

> **Laboratorio interactivo: Un cambio de requisito: agrega la categoría «sin clasificar» y mira qué pruebas avisan**
>
> El paquete `registro/` completo, sus 24 pruebas y tres pruebas nuevas para el requisito, todo dentro de la página. Elige una de las cuatro versiones del código y pulsa «Correr las pruebas»: verás cada prueba en verde o en rojo, y la lectura te dice qué significa. Cada versión llena las cajas de código con su texto: puedes editarlas a mano y volver a correr.
>
> Las pruebas corren con pytest de verdad, dentro de la página. La primera vez tarda unos segundos, porque se descargan Python y pytest.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/11-proyecto-final.html#11-lab-2

## Ejecutarlo desde la terminal, en cada sistema operativo

Ya tienes todas las piezas. `python -m registro` le pide a Python que ejecute el paquete `registro` como programa, y lo que corre es su `__main__.py` (capítulo 7). Con el entorno activo, el comando es el mismo en Windows, macOS y Linux, porque el entorno virtual pone en el `PATH` (la lista de carpetas donde el sistema busca los programas) su propio `python` (la diferencia entre `py` y `python3` solo importa antes de activarlo). Y `argparse`, la biblioteca estándar que lee los argumentos de la terminal, te regala la ayuda:

```
python -m registro -h
```

```
usage: python -m registro [-h] [--archivo ARCHIVO]
                          {total,categorias,meses,agregar} ...
```

Esa línea de uso dice algo que sorprende la primera vez: la opción `--archivo` va **antes** de la orden, no después. `python -m registro total --archivo otro.csv` se rechaza con `unrecognized arguments`, y el código de salida es 2, el que usa `argparse` cuando la línea de comandos no se entiende. Lo correcto es `python -m registro --archivo otro.csv total`. Eso pasa porque `--archivo` es una opción del programa y no de la orden `total`. Para no tocar tus datos, la práctica de abajo usa siempre una copia.

Hay algo que sí cambia de un sistema a otro, y lo ves en los errores: la ruta en `Error: no encuentro el archivo carpeta\gastos.csv` se escribe con `\` en Windows y con `/` en macOS y Linux. Lo demás (la codificación, los saltos de línea, los totales) es igual, porque el código lo dejó fijo en lugar de depender de lo que cada sistema trae por defecto: ese es el valor de haber escrito `encoding="utf-8"` y `newline=""` en el capítulo 9.

### Práctica (en la terminal): El registro de gastos en tu terminal

Ya tienes el proyecto `gastos` ([gastos.zip](https://aaramirez.github.io/programacion-python/gastos.zip)) descomprimido, el entorno virtual creado y activo, y las dependencias instaladas. Abre la terminal en la carpeta `gastos`.

```
python -m registro total
python -m registro categorias
python -m registro meses
```

Ahora agrega un gasto, pero a una copia del archivo, para no cambiar los datos del curso.

```
# Windows
copy datos\gastos.csv mis-gastos.csv

# macOS y Linux
cp datos/gastos.csv mis-gastos.csv
```

```
python -m registro --archivo mis-gastos.csv agregar 2026-12-08 "Pan" comida 2.50
python -m registro --archivo mis-gastos.csv total
python -m registro --archivo mis-gastos.csv categorias
python -m registro total --archivo mis-gastos.csv
```

1. Compara la salida de los tres primeros comandos con las cifras de la sección de reportes.
2. Corre el `agregar` y después el `total` de la copia. Abre `mis-gastos.csv` con un editor de texto y mira la última línea.
3. Corre el último comando, con `--archivo` después de la orden, y lee el mensaje.
4. Corre `python -m registro total` otra vez, sobre el archivo original.

**Qué observar:** los tres primeros comandos imprimen `12 gastos, total 275,99 USD` y las dos tablas. Tras el `agregar`, el programa responde `Agregado: Pan (comida) 2,50 USD`, el total de la copia es `13 gastos, total 278,49 USD`, el archivo tiene una línea nueva (`2026-12-08,Pan,comida,2.50`) y en `categorias` comida sube a `131,75 USD`. El último comando de la copia no corre: `unrecognized arguments`. Y el archivo original no cambió: sigue en 12 gastos. Al terminar, borra la copia (`del mis-gastos.csv` en Windows, `rm mis-gastos.csv` en macOS y Linux).

El laboratorio siguiente es esa misma terminal dentro de la página. Corre el paquete verdadero con Pyodide (Python en el navegador, capítulo 1): lo que haces ahí no toca ningún archivo de tu computador, y al cerrar la página vuelve todo a los 12 gastos.

> **Laboratorio interactivo: El registro de gastos en la página: agrega gastos, genera reportes y corre sus pruebas**
>
> Elige una orden y pulsa «Ejecutar». Con «agregar» puedes escribir un gasto válido o uno inválido (hay botones con ejemplos de entradas que fallan) y ver qué módulo interviene, qué imprime el programa y con qué código de salida termina. «Correr las pruebas» ejecuta las 24 pruebas del paquete.
>
> Corre el paquete `registro/` verdadero con Python dentro de la página. Nada sale de tu computador: al recargar, vuelven los 12 gastos. La primera vez tarda unos segundos, porque se descarga Python.
>
> Se usa en la página: https://aaramirez.github.io/programacion-python/11-proyecto-final.html#11-lab-1

## Pedirle a un asistente que mejore el proyecto: tipos, validación, manejo de errores y pruebas

Un asistente de inteligencia artificial (*AI assistant*) puede ser un buen compañero para mejorar un proyecto como este, con una condición: **tú sigues siendo quien decide**. El asistente escribe rápido y con seguridad aunque se equivoque, y el código que acepta tiene tu nombre. Cómo trabajar bien con uno se explica en [Ingeniería de software, capítulo 11](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html); aquí se aplica al registro.

**Qué pedirle.** Cuatro mejoras salen solas del recorrido de este capítulo:

| Mejora | Dónde está el hueco |
|---|---|
| **Tipos** (*type hints*) | Casi todo el paquete ya los tiene (`list[Gasto]`, `Iterator[Gasto]`); falta revisarlos con un verificador de tipos, como mypy o pyright, que los comprueba sin ejecutar el programa |
| **Validación de la entrada** | El CSV con una columna de menos o con BOM da un `KeyError` en lugar de un mensaje claro |
| **Manejo de errores** | Un dato malo en el archivo no dice en qué fila está |
| **Pruebas** | Las órdenes `categorias` y `meses` no tienen prueba, ni tampoco el JSON mal formado |

**Cómo pedirlo.** Una petición buena es pequeña, concreta y trae su contexto: el código y las pruebas que importan, la restricción y el resultado esperado.

```
Este es el paquete registro (te pego almacen.py, modelo.py y los tests).
Si el CSV no trae la columna «categoria», hoy sale un KeyError sin explicación.
Quiero que leer_gastos lance ErrorDeGasto con un mensaje que diga qué columna falta.
No cambies los nombres públicos, no agregues dependencias y usa solo Python 3.11 o más nuevo.
Escribe primero la prueba que falle y después el cambio.
```

**Cómo revisar lo que propone.** Esta es la parte que no se delega:

1. **Corre las pruebas antes y después.** Antes, verde; después del cambio, verde otra vez, más la prueba nueva. Si el asistente toca una prueba vieja, pregunta por qué: a veces la modifica para que «pase», y eso borra justo el aviso.
2. **Lee el diff** (*diff*, la lista de líneas que cambiaron), línea por línea. ¿Tocó algo que no pediste? ¿Cambió nombres que otros usan?
3. **Desconfía de lo que esconde errores:** un `except Exception: pass` hace que todo «funcione» mientras no avisa nada, y el capítulo 10 explica por qué se atrapa el error preciso.
4. **Mira `requirements.txt`.** Una dependencia nueva que no pediste es una decisión que alguien tomó por ti.
5. **Pide la prueba primero.** Una prueba que falla es el enunciado exacto de lo que quieres; sin ella, no hay manera de saber si lo logró.
6. **No pegues datos privados.** Los gastos del curso son inventados; los tuyos de verdad, no los pegues en un servicio ajeno si no sabes qué hace con ellos.

Veamos cómo avisan las pruebas. Imagina que el asistente «simplifica» `total` para que use `float`, que parece más corto:

```
def total(gastos: Iterable[Gasto]) -> Decimal:
    return sum(float(g.monto) for g in gastos)
```

El código parece correcto y el programa hasta se ejecuta, pero las pruebas lo atrapan: `python -m pytest tests` termina con `1 failed, 23 passed`, y la falla es `assert 275.99 == Decimal('275.99')`. Hay 24 pruebas y solo `test_total` avisa, porque mira el tipo exacto del resultado; la prueba de la terminal, que compara texto, no lo notaría. Revisar a conciencia es leer el diff **y** correr las pruebas, y las pruebas existen para cuando el diff parece inocente.

## En otros lenguajes

La parte de «programa de terminal con código de salida» es igual en todos los lenguajes; cambian las herramientas. En JavaScript con Node, los argumentos llegan en `process.argv` (sin una biblioteca como `argparse`, el análisis es manual) y el código de salida se fija con `process.exitCode`:

```
const [orden] = process.argv.slice(2);
if (orden === "total") {
  console.log("12 gastos, total 275,99 USD");
} else {
  console.error("Error: orden desconocida:", orden);
  process.exitCode = 1;
}
```

`node registro.js total` imprime `12 gastos, total 275,99 USD`, y con cualquier otra orden imprime el error por `console.error` (la salida de errores, como `sys.stderr`) y termina con código 1.

> **En la práctica.** **Dónde corren las pruebas de un proyecto real.** En un equipo, las pruebas casi nunca se corren a mano antes de entregar: un servicio de **integración continua** (*continuous integration*, CI), como GitHub Actions, las ejecuta solas cada vez que alguien sube un cambio, y avisa si alguna falla antes de que el cambio se junte con el resto. Por eso importa que un proyecto se pueda armar desde cero con dos comandos, crear el entorno virtual e instalar `requirements.txt`: la máquina que corre las pruebas parte de cero, igual que tú al descomprimir el zip. Cuando un proyecto se publica para que otros lo instalen con `pip`, además de `requirements.txt` declara su nombre, su versión y sus dependencias en un archivo `pyproject.toml`, que define el **PEP** (*Python Enhancement Proposal*, propuesta de mejora de Python) 621. La integración continua se explica en [DevOps](https://aaramirez.github.io/devops/03-integracion-continua.html).

## Lo que te llevas

**Dividir, guardar, proteger y probar: el esqueleto de cualquier programa en Python.** *Dividir*: un archivo por responsabilidad (`modelo.py` con las reglas, `almacen.py` con el archivo, `reportes.py` con los totales y `__main__.py` con la terminal), con las dependencias yendo en un solo sentido. *Guardar*: los datos en un formato de texto abierto, con la codificación escrita, y leídos de a uno con un generador cuando basta con recorrerlos una vez. *Proteger*: una jerarquía de excepciones propia, lanzada donde se descubre el problema y atrapada en el borde del programa, con un mensaje claro en la salida de errores y un código de salida distinto de cero. *Probar*: pruebas que cuidan cada parte, que avisan cuando un cambio rompe algo, y un ciclo (rojo, verde, revisar) para cambiar requisitos sin miedo. Y un asistente de inteligencia artificial puede ayudar con cualquiera de los cuatro, mientras lo que proponga se lea, se pruebe y se entienda antes de aceptarlo. Con esto, el curso queda cerrado: lo siguiente es usar Python para trabajar con datos, y [Ciencia de datos](https://aaramirez.github.io/ciencia-de-datos/temario.html) es el curso donde sigue.

## Pruébate

### Pruébate

- **¿Por qué `python -m registro total --archivo otro.csv` falla y `python -m registro --archivo otro.csv total` funciona?**
  Respuesta: Porque `--archivo` es una opción del programa, no de la orden `total`, y `argparse` la espera antes de la orden. Si va después, no la reconoce y sale con código 2.
- **Un gasto con monto `doce` y un gasto con monto `-5` lanzan la misma excepción, `MontoInvalido`. ¿Por qué no `ValueError`?**
  Respuesta: Porque `MontoInvalido` es del registro: hereda de `ErrorDeGasto`, de modo que `main` atrapa con un solo `except` todos los problemas de un gasto y los distingue de un error de programación de verdad, como un `KeyError`.
- **`total(del_mes(leer_gastos(ruta), "2026-12"))` se ejecuta bien. Si lo guardas en una variable y llamas a `total` dos veces sobre ella, la segunda da 0,00 USD. ¿Por qué?**
  Respuesta: Porque `del_mes` y `leer_gastos` son generadores, y un generador se consume una sola vez: tras el primer `total`, ya entregó todos sus gastos y no le queda ninguno.
- **El comando `agregar` recibe un monto inválido. ¿Queda algo escrito en el archivo?**
  Respuesta: No. `Gasto.desde_texto` lanza la excepción antes de que se llame a `guardar_csv`, y `main` termina con código 1 sin haber tocado el archivo.
- **Una prueba vieja se pone en rojo después de cambiar el código. ¿Qué haces?**
  Respuesta: Lees qué comprueba y decides: si el cambio rompió algo que funcionaba, arreglas el código; si el requisito cambió ese comportamiento a propósito, actualizas la prueba. No la borras ni la cambias solo para que el rojo desaparezca.
- **¿Por qué `main` recibe `argv` como parámetro y devuelve un número en lugar de llamar a `sys.exit`?**
  Respuesta: Para poder llamarlo desde una prueba con una lista de argumentos y comprobar el código que devuelve, sin lanzar un programa aparte ni terminar el proceso de pytest.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué significan por convención los códigos de salida mayores que 1 (2, 126, 127, 130) y para qué los usan los scripts y la integración continua?
   Pista: busca «exit codes convention linux».
2. ¿Por qué `os.replace` es una operación atómica, y qué garantiza el sistema operativo cuando se usa para reemplazar un archivo?
   Pista: busca «os.replace atomic rename».
3. ¿Cómo se agregaría al registro una orden nueva, por ejemplo `mes 2026-12`, con un subcomando de `argparse`?
   Pista: busca «argparse add_subparsers».
4. ¿Qué es la cobertura de pruebas (*test coverage*) y qué herramienta la mide en Python?
   Pista: busca «coverage.py pytest-cov».
5. ¿Cómo se declaran dependencias opcionales (por ejemplo, `pytest` solo para desarrollo) en `pyproject.toml`?
   Pista: busca «pyproject.toml optional-dependencies».
6. Si corrieras mypy sobre el paquete `registro`, ¿qué errores concretos podría encontrar y cuáles no?
   Pista: busca «mypy common issues».

## Para saber más

### Para saber más

- [argparse](https://docs.python.org/es/3/library/argparse.html) · el módulo de la biblioteca estándar que lee los argumentos de la terminal, con subcomandos como los de registro, en español
- [Cómo escribir y ejecutar pruebas con pytest](https://docs.pytest.org/en/stable/how-to/index.html) · la guía oficial de pytest: assert, fixtures y parametrización, en inglés
- [El módulo csv](https://docs.python.org/es/3/library/csv.html) · leer y escribir CSV con DictReader y writer, en español
- [Escribir el archivo pyproject.toml](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/) · cómo declara un proyecto su nombre, versión y dependencias, en inglés
- [Programar con un asistente de inteligencia artificial](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html) · cómo pedir, revisar y probar el código que propone, en el curso de Ingeniería de software
