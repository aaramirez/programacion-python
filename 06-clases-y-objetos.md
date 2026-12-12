---
titulo: "Tus propios tipos: clases y objetos"
curso: "Programación en Python"
posicion: "Capítulo 06 de 11"
url: https://aaramirez.github.io/programacion-python/06-clases-y-objetos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
