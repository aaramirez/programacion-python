---
titulo: "Excepciones en Python"
curso: "Programación en Python"
posicion: "Capítulo 10 de 11"
url: https://aaramirez.github.io/programacion-python/10-excepciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
