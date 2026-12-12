---
titulo: "Proyecto final: el registro de gastos completo"
curso: "Programación en Python"
posicion: "Capítulo 11 de 11"
url: https://aaramirez.github.io/programacion-python/11-proyecto-final.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
