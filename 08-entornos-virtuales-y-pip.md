---
titulo: "Entornos virtuales y paquetes con pip"
curso: "Programación en Python"
posicion: "Capítulo 08 de 11"
url: https://aaramirez.github.io/programacion-python/08-entornos-virtuales-y-pip.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
