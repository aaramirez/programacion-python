---
titulo: "Tabla de contenido"
curso: "Programación en Python"
url: https://aaramirez.github.io/programacion-python/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
