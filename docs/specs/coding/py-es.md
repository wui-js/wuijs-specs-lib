# PY

Reglas generales para Python. Aplican a todo archivo `.py` del alcance del proyecto.

> Traducción de lectura. El texto normativo es `src/wui-js/specs/coding/py-0.1.md`.

## 1. Cabecera

Un archivo `.py` que se ejecuta directamente lleva `#!/usr/bin/env python3` en su primera línea. Un módulo que solo se
importa no la lleva.

Debajo va el docstring del módulo: **una sola línea** que nombra el rol del archivo.

```python
#!/usr/bin/env python3
"""Single index of the UI tree that every static check reads."""
```

---

## 2. Indentación

La indentación usa el carácter tabulador `\t`, un nivel por bloque, sin excepción. Python usa la indentación como
sintaxis, así que mezclar tabuladores y espacios en un mismo archivo no es un problema de estilo sino de ejecución.

La continuación de una expresión dentro de paréntesis se indenta con un tabulador adicional, nunca con espacios hasta el
paréntesis de apertura.

---

## 3. Líneas en blanco

- Entre dos funciones o clases de nivel superior: **una sola línea en blanco**. Nunca dos.
- Entre dos métodos de la misma clase: una sola línea en blanco.
- **Dentro del cuerpo de una función: ninguna.** Ni al inicio, ni al final, ni entre etapas lógicas. Una función que
  necesita respirar por dentro está haciendo dos cosas y debe dividirse.
- Una línea en blanco después del bloque de `import`, y una después de las declaraciones de módulo, antes de la primera
  función.

```python
# correcto
RE_KEY = re.compile(r"^\w+:")

def parseLine(line):
	match = RE_KEY.match(line)
	if not match:
		return None
	return match.group(0)

def parseFile(path):
	return [parseLine(line) for line in open(path)]
```

---

## 4. Declaraciones al inicio del bloque

Las constantes de módulo, las expresiones regulares compiladas y las variables de estado van **al inicio del archivo**,
después del bloque de `import` y antes de la primera función. No se colocan entre funciones ni más abajo por su primer
uso.

Orden del archivo:

1. Constantes de valor (`UPPER_SNAKE`).
2. Expresiones regulares compiladas (`RE_*`).
3. Variables de estado del módulo, si las hay.
4. Funciones auxiliares.
5. Clases.
6. Punto de entrada (`main()` y su `if __name__ == "__main__":`).

Dentro de una función rige la misma regla a pequeña escala: las asignaciones que la función usa a lo largo de su cuerpo
van al comienzo, no dispersas donde se necesitan por primera vez.

---

## 5. Nomenclatura de identificadores

Los identificadores van en inglés. Variables, parámetros, funciones y métodos en **camelCase**; clases en
**PascalCase**; constantes de módulo en **UPPER_SNAKE**.

```python
RE_DATA_KEY = re.compile(r'data-key="([^"]+)"')

class MarkupIndex:
	def handleStartTag(self, tag, attrs):
		elementDepth = len(self.stack)
```

Es una desviación deliberada de PEP 8, que pide `snake_case`. Un proyecto WUIJS mezcla Python con JavaScript y otros
lenguajes que comparten conceptos con el mismo nombre (`sectionSlug`, `clientIp`, `rateLimit`); un concepto escrito de
dos formas según el archivo obliga a una traducción mental en cada salto. La coherencia entre lenguajes vale más que la
coherencia con la convención de uno de ellos.

**Única excepción**: lo que impone la biblioteca estándar o un protocolo externo (`handle_starttag` de `html.parser`,
`__name__`, `sys.argv`) conserva su nombre. Esto incluye las sobrescrituras de métodos definidos por una interfaz de la
biblioteca estándar o de terceros (`handle_starttag` en una subclase de `HTMLParser`). No es estilo, es la interfaz.

Un guion bajo inicial marca lo privado del módulo o de la clase (`_serve`, `self._elements`).

---

## 6. Nomenclatura de funciones y métodos

Toda función y método, público o privado, se nombra **`{verbo}{Sustantivo}`** (con la capitalización de §5). El verbo
dice qué hace y va primero; el sustantivo, sobre qué opera, va después del verbo, nunca antes.

```python
parseSelector(selector)      # correcto
resolveClientIp(request)     # correcto
buildEnvFile(environment)    # correcto

selectorParser(selector)     # incorrecto: un sustantivo, no dice qué hace
process(data)                # incorrecto: sin sustantivo
handle(x)                    # incorrecto: verbo vacío
```

Prefijos de verbo recomendados:

| Verbo     | Significado                                          |
| --------- | ---------------------------------------------------- |
| `parse`   | Convierte texto en una estructura.                   |
| `build`   | Construye un valor nuevo a partir de sus partes.     |
| `resolve` | Decide un valor entre varias fuentes posibles.       |
| `load`    | Lee desde disco o desde la red.                      |
| `write`   | Escribe a disco.                                     |
| `check`   | Verifica y devuelve un booleano.                     |
| `run`     | Ejecuta un proceso completo y devuelve su resultado. |
| `render`  | Produce la forma de salida de algo ya calculado.     |

**Excepciones aceptadas**: un predicado puede llamarse `isX`/`hasX` en vez de `checkX`, y el punto de entrada
convencional es `main()`.

Una función declarada dentro de otra función o método sigue la misma estructura. Su nombre ya está acotado por la
función que la contiene, así que se mantiene simple y nunca repite el nombre de su padre.

---

## 7. Manejo de errores

- **Retorno temprano**: valida y retorna en el caso que no aplica, sin un `else` anidado.
- Un `except` nombra la excepción que espera. `except Exception` solo donde el objetivo explícito es mantener vivo el
  proceso (un runner que recoge la falla de un test), y ahí el error se reporta, nunca se descarta en silencio.
- `except: pass` está prohibido sin excepción.

---

## 8. Nomenclatura de archivos

Un script que solo se ejecuta directamente se nombra en kebab-case, como los archivos de los demás lenguajes
(`docs-check.py`). Un módulo que se importa, incluido un script que además se importa, se nombra en minúsculas y
`snake_case` (`lang_es.py`): la sentencia `import` solo acepta un identificador válido, así que un guion en el nombre de
un módulo es un error de sintaxis.

Cada archivo agrupa un solo rol dentro de su paquete.

---

## Verificación

```bash
# §1 — docstrings de más de una línea al inicio del módulo
find {scope} -name "*.py" | xargs awk 'FNR<=3 && /^"""/ && !/^""".*"""$/ {print FILENAME":"FNR}'

# §2 — indentación con espacios
grep -rnE "^( {2}| {4})" {scope} --include="*.py"

# §3 — dos o más líneas en blanco consecutivas
find {scope} -name "*.py" | xargs awk 'FNR==1{b=0} /^[ \t]*$/{if(b){print FILENAME":"FNR}; b=1; next} {b=0}'

# §5 — funciones en snake_case fuera de clases con clase base (las sobrescrituras de una interfaz impuesta conservan su nombre)
find {scope} -name "*.py" | xargs awk 'FNR==1{o=0} /^class /{o=($0 ~ /^class [A-Za-z0-9_]+\(.+\)/)} /^[^[:space:]#]/ && !/^class /{o=0} /^[[:space:]]*def [a-z]+_[a-z_]+\(/ && !o {print FILENAME":"FNR}'

# §7 — except desnudo y except silencioso
grep -rnE "^[[:space:]]*except[[:space:]]*:|^[[:space:]]*except[^:\"']*:[[:space:]]*pass([^[:alnum:]_]|$)" {scope} --include="*.py"

# §8 — módulos con guion (archivos sin shebang)
find {scope} -name "*-*.py" | while read f; do head -1 "$f" | grep -q "^#!" || echo "$f"; done
```

## Revisión manual

- §1: el docstring describe el rol real del archivo.
- §3: líneas en blanco dentro de cuerpos de función.
- §4: las declaraciones del inicio del bloque están completas, ninguna dispersa.
- §5: un método en snake_case dentro de una clase con clase base es válido solo si sobrescribe una interfaz impuesta.
- §6: el nombre de cada función dice qué hace.
- §7: cada `except Exception` está justificado.
- §8: un script en kebab-case nunca se importa; un script nombrado en `snake_case` se importa en alguna parte.
