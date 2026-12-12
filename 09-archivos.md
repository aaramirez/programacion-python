---
titulo: "Leer y guardar archivos"
curso: "Programación en Python"
posicion: "Capítulo 09 de 11"
url: https://aaramirez.github.io/programacion-python/09-archivos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
