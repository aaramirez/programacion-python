---
titulo: "Módulos, paquetes y la biblioteca estándar"
curso: "Programación en Python"
posicion: "Capítulo 07 de 11"
url: https://aaramirez.github.io/programacion-python/07-modulos-y-paquetes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
