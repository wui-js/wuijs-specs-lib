# SH

Reglas generales para scripts de shell. Aplican a todo archivo `.sh` del alcance del proyecto, tanto scripts ejecutables
como archivos de biblioteca cargados con `.`.

> Traducción de lectura. El texto normativo es `src/wui-js/specs/coding/sh-0.1.md`.

## 1. Cabecera

Todo script comienza con `#!/usr/bin/env bash` seguido inmediatamente de `set -eu` (aborta ante una variable no definida
o un comando fallido), sin línea en blanco entre ambos.

```bash
#!/usr/bin/env bash
set -eu
```

Sin excepciones: un archivo de biblioteca cargado con `.` lleva la misma cabecera y ningún comentario que lo identifique
como biblioteca.

---

## 2. Indentación

La indentación usa el carácter tabulador `\t`.

---

## 3. Líneas en blanco

- El separador es **una sola línea en blanco, nunca dos o más seguidas**, en cualquier parte del archivo, incluido el
  contenido de un heredoc.
- Ninguna línea en blanco entre `#!/usr/bin/env bash` y `set -eu`.
- Ninguna línea en blanco dentro de un bloque de asignaciones de variables relacionadas.
- Una línea en blanco entre funciones consecutivas.
- Una línea en blanco antes y después de una etiqueta de bloque (§4).
- **Dentro del cuerpo de una función no es válida ninguna línea en blanco**, incluidas las funciones anidadas. El
  contenido literal de un heredoc es texto, no un separador de sentencias: ahí aplica solo la primera regla.
- **Fuera de los casos anteriores, una sección de nivel superior que no es un bloque de asignaciones no tiene líneas en
  blanco internas.** Una línea en blanco es válida solo cuando uno de sus dos vecinos (ignorando comentarios) es la
  última o la primera línea de un bloque de asignaciones: una línea `NAME=value`, o una guarda asignadora corta (`[
  condition ] && NAME=value`), con las continuaciones con `\` incluidas.

```bash
TARGET_LANG=""
PATHS=()

for arg in "$@"; do
	...
done
[ -n "$TARGET_LANG" ] || die "Missing --lang. See --help."
```

La línea en blanco es válida porque `PATHS=()` cierra un bloque de asignaciones. Una línea en blanco después de `done`
no lo sería: ni `done` ni la guarda que le sigue son asignaciones.

---

## 4. Etiquetas de bloque

Una etiqueta de bloque marca el inicio de un bloque temático del script: una palabra o frase corta en mayúsculas, justo
antes del bloque que nombra, opcionalmente seguida de una aclaración libre después de una raya o entre paréntesis.

```bash
# LOAD CONFIG

APP_NAME=$(getConfig "appName")

# REQUIREMENTS — jq

command -v jq >/dev/null 2>&1 || { ... }
```

Las directivas `# shellcheck ...` son sintaxis, no etiquetas (`specs-0.1.md` §8).

---

## 5. Estructura de bloques

Todo script se organiza en bloques fijos, en este orden, cada uno marcado con una etiqueta `# {BLOQUE}` de una línea en
mayúsculas, con una línea en blanco antes y después. **Los bloques solo definen; la ejecución ocurre en `MAIN`.**

### 5.1. Scripts ejecutables

| Bloque      | Contenido                                                                                   | Obligatorio |
| ----------- | ------------------------------------------------------------------------------------------- | ----------- |
| `GLOBAL`    | la carga de archivos de biblioteca compartidos, y las variables usadas por más de un bloque | sí          |
| `HELPERS`   | funciones utilitarias, `help()` incluida                                                    | sí          |
| `ARGUMENTS` | variables `ARGS_*` con su valor por defecto, y `parseArguments()`                           | sí          |
| `VALIDATE`  | coherencia de argumentos y dependencias (comandos requeridos, valores aceptados)            | no          |
| `ACTIONS`   | funciones secuenciales del proceso                                                          | no          |
| `COMMANDS`  | una función por comando, nombrada `command{Name}`                                           | no          |
| `CLEANUP`   | `cleanup()`, invocada desde un `trap`                                                       | no          |
| `MAIN`      | solo llamadas a funciones ya definidas                                                      | sí          |

La configuración no es un bloque: se carga en `loadConfig()`, la primera función de `ACTIONS`, porque lee archivos y
puede abortar. Sus resultados van a variables `GLOBAL_*`.

`MAIN` tiene dos formas, según si el script tiene comandos o no:

```bash
parseArguments "$@"        parseArguments "$@"
validateArguments          loadConfig
loadConfig                 runCommand "$ARGS_COMMAND"
syncFiles
buildBinary
```

Con comandos, un despachador compartido resuelve el nombre del comando a su función `command{Name}` y aborta con un
mensaje uniforme cuando no existe: ningún script escribe su propio `case` de despacho.

### 5.2. Archivos de biblioteca

Un archivo cargado con `.` no tiene `ARGUMENTS` ni `MAIN`. Sus funciones se agrupan por naturaleza en bloques
etiquetados, por ejemplo:

| Bloque     | Agrupa                                             |
| ---------- | -------------------------------------------------- |
| `GLOBAL`   | variables de estado compartidas                    |
| `FORMAT`   | dan formato a sus argumentos y los devuelven       |
| `INPUT`    | leen desde STDIN                                   |
| `OUTPUT`   | escriben en STDOUT                                 |
| `DATA`     | leen y parsean formatos de archivo                 |
| `PLATFORM` | consultan el sistema operativo y la toolchain      |
| `CONTROL`  | flujo de ejecución compartido (despacho, limpieza) |

Una utilidad de shell genérica y la lógica de dominio de un proyecto viven en archivos de biblioteca separados.

### 5.3. Posición de las funciones

- Una función utilitaria o auxiliar usada por un solo bloque va en `HELPERS`.
- Una función que es **parte del proceso** y solo la llama otra función del mismo bloque se declara en ese bloque, junto
  a su llamador; no se sube a `HELPERS`.

### 5.4. Orden de las funciones que invoca `MAIN`

Dentro de cada bloque, las funciones que `MAIN` invoca **directamente por nombre** se declaran en el mismo orden en que
`MAIN` las invoca. El orden entre bloques sigue fijado por §5.1: esta regla nunca mueve una función a otro bloque, solo
ordena dentro de cada uno.

```bash
# ACTIONS

loadConfig() { ... }
seedModule() { ... }
installDatabase() { ... }

# MAIN

parseArguments "$@"
loadConfig
seedModule
installDatabase
```

No aplica a lo que `MAIN` no invoca por nombre: las funciones de `COMMANDS` (alcanzadas a través del despachador) y los
auxiliares o funciones internas ubicados según §5.3.

---

## 6. Variables y funciones

- **Variables globales y de configuración**: `UPPER_SNAKE_CASE` con el prefijo del bloque que las declara
  (`GLOBAL_APP_NAME`, `ARGS_ENV`, `ACTIONS_COUNT`). El prefijo indica de dónde viene cada valor sin tener que buscarlo.
  Una variable usada solo por su propio bloque lleva el prefijo de ese bloque; una que cruza bloques va en `GLOBAL`. El
  prefijo de `ARGUMENTS` es **`ARGS_`**, no `ARGUMENTS_`.
- **Sin arreglos asociativos** (`declare -A`): requieren bash 4, y el bash del sistema en macOS es 3.2. El prefijo hace
  la misma agrupación sin elevar el requisito.
- **Variables locales de función**: `lowerCamelCase` o una palabra simple en minúscula, siempre declaradas con `local`
  (`local msg="$1"`, `local key="$1" file="$2"`). Van al inicio del bloque que las usa, o tan pronto como estén
  disponibles sus dependencias. Una función sin fases distintas tiene un solo `local` con todas sus variables; un
  segundo `local` se justifica solo cuando ese grupo depende de algo que ocurre después del primero (`shift`, una
  validación que puede terminar la función, un cálculo previo).
- **Funciones**: `[{módulo}]{verbo}{Sustantivo}` en camelCase. El verbo nombra la acción y el sustantivo sobre qué opera
  (`getConfig`, `parseArguments`). Un prefijo de módulo opcional agrupa las funciones de un módulo, ya que bash no tiene
  espacios de nombres; va antes del verbo (`backupCompress`, `commandStart`, `menuPrint`). No se permite una función
  nombrada solo con su módulo.

```bash
# correcto
getAbsPath() { ... }
getChecksum() { ... }
menuPrint() { ... }
backupCompress() { ... }

# incorrecto: sin verbo
absPath() { ... }
checksum() { ... }

# incorrecto: nombrada solo con su módulo
menu() { ... }
```

- **Asignaciones alineadas**: cuando líneas consecutivas asignan variables desde la misma función, los paréntesis de
  apertura se alinean en la misma columna, de modo que los nombres de las claves se lean como una columna.

```bash
APP_NAME=$(      getConfig "appName")
APP_DOMAIN=$(    getConfig "appDomain")
DB_HOST=$(       getConfig "dbHost")
```

- **Booleanos**: los strings literales `true`/`false` (no `0`/`1`), evaluados directamente como comando (`if $CLEAR;
  then`), no con `[ "$CLEAR" = "true" ]`.

---

## 7. Confirmaciones

Toda acción opcional o destructiva se condiciona a una función de confirmación encadenada con `&&`/`||`, nunca con un
`if`/`else` explícito para este caso.

```bash
ask "Clear the database? (WARNING: irreversible)" && {
	...
} || true
```

El `|| true` final es obligatorio salvo que la falta de confirmación deba abortar el script; entonces se reemplaza por
`|| { echo "..."; exit 1; }`.

---

## 8. Texto de ayuda

El texto de ayuda se escribe con `cat <<-EOF`, sin comillas para que las sustituciones se expandan. Sus secciones van
siempre en este orden, omitiendo las que no aplican. Sigue la estructura de las páginas `man(7)` con la convención de
las CLI con subcomandos: los comandos antes que las opciones, y las listas de valores de argumentos entre ambos.

| #   | Sección                                      | Contenido                                           |
| --- | -------------------------------------------- | --------------------------------------------------- |
| 1   | título                                       | `name.sh — summary`, sin encabezado                 |
| 2   | `USAGE`                                      | una línea por forma de invocación                   |
| 3   | `DESCRIPTION`                                | qué hace y por qué, en prosa o en pasos numerados   |
| 4   | `COMMANDS`                                   | un subcomando por línea                             |
| 5   | listas de valores (`SET`, `CATEGORIES`, ...) | los valores que acepta un argumento u opción        |
| 6   | `OPTIONS`                                    | una opción por línea, `-h, --help` siempre al final |
| 7   | archivos (`OUTPUTS`, ...)                    | lo que la herramienta escribe o genera              |
| 8   | notas                                        | párrafos sin encabezado                             |
| 9   | pie destacado (`Requires:`, ...)             | requisitos o advertencias                           |

Un párrafo que explica una sección específica va justo después de ella y se mueve con ella; solo el texto general de
cierre va en las notas. Una lista de valores generada desde un catálogo la imprime una función y nunca se escribe a
mano. Los encabezados de sección pueden ir resaltados; el resto del texto no lleva formato.

---

## 9. Variables heredables

Una variable que es un contrato entre un script y los scripts que invoca (una bandera no interactiva, una bandera de
verbosidad) se declara siempre en la forma que respeta el entorno, y se exporta tras parsear los argumentos.

```bash
ARGS_YES_ALL=${ARGS_YES_ALL:-false}
...
export ARGS_YES_ALL
```

Escribir solo `ARGS_YES_ALL=false` sobrescribe el valor heredado y rompe la cadena en silencio.

---

## Verificación

```bash
# §1 — cabecera
find {scope} -name "*.sh" | while read f; do [ "$(head -2 "$f")" = "$(printf '#!/usr/bin/env bash\nset -eu')" ] || echo "$f"; done

# §2 — indentación con espacios
grep -rnE "^( {2}| {4})" {scope} --include="*.sh"

# §3 — dos o más líneas en blanco consecutivas
find {scope} -name "*.sh" | xargs awk 'FNR==1{b=0} /^[ \t]*$/{if(b){print FILENAME":"FNR}; b=1; next} {b=0}'

# §6 — arreglos asociativos
grep -rnE "declare[[:space:]]+-A" {scope} --include="*.sh"
```

## Revisión manual

- §3: líneas en blanco dentro de las funciones y en las secciones de nivel superior.
- §4: cada etiqueta nombra el bloque que encabeza.
- §5.1: bloques presentes y su orden; §5.3: posición de las funciones de uso único; §5.4: orden de las funciones que
  invoca `MAIN`.
- §6: formas de los nombres de variables y funciones (`[{módulo}]{verbo}{Sustantivo}`); si un segundo `local` se
  justifica por una dependencia posterior.
- §8: secciones de la ayuda y su orden.
- §9: variables heredables declaradas con `${VAR:-default}` y exportadas.
