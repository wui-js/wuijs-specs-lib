# Java

Reglas generales para archivos fuente Java (`.java`).

> Traducción de lectura. El texto normativo es `src/wui-js/specs/coding/java-0.1.md`.

## 1. Indentación

- La indentación usa un tabulador `\t` por nivel de anidamiento.
- Una sentencia dividida en varias líneas indenta sus líneas de continuación un nivel más que la sentencia.

```java
// correcto
Uri[] results = resultCode == Activity.RESULT_OK && data != null
	? new Uri[]{ data.getData() } : null;
```

---

## 2. Saltos de línea

- Una línea en blanco después del encabezado del archivo cuando existe, después de `package` y después del bloque de
  `import`.
- Una línea en blanco al inicio del cuerpo de una clase, entre grupos de campos y entre miembros (constructores,
  métodos, clases anidadas).
- Sin líneas en blanco entre declaraciones del mismo grupo de campos.
- Sin líneas en blanco dentro del cuerpo de constructores y métodos.
- Ninguna línea compuesta solo de espacios o tabuladores, sin espacios al final de la línea, nunca dos líneas en blanco
  consecutivas.

---

## 3. Llaves y sentencias

- La llave de apertura va al final de la línea que abre el bloque, nunca en una línea propia.
- Una sentencia por línea.
- Un bloque con una sola sentencia conserva sus llaves, salvo una salida anticipada escrita en una línea: `if (callback
  == null) return;`.
- En un `switch`, cada `case` se indenta un nivel dentro del `switch`. Un `case` cuya única sentencia va seguida de
  `break` puede quedar en una línea.

```java
// correcto
switch (type) {
	case "camera":
		openCamera();
		break;
	case "files": openFiles(); break;
}

// incorrecto
if (callback == null)
	return;
```

---

## 4. Nomenclatura

- Clases, interfaces y enums en PascalCase. Métodos, campos, parámetros y variables locales en camelCase. Constantes
  (`static final` con un valor inmutable) en UPPER_SNAKE_CASE.
- Identificadores en inglés.
- Las siglas (`JSON`, `HTML`, `URL`, `HTTP`, `ID`, `UUID`, `SSL`) se escriben en camelCase forzado dentro de los
  identificadores: solo la primera letra en mayúscula (`deepLinkUrl`, `getJsonObject()`, `requestUrl`). El nombre de una
  clase conserva una sigla completa en mayúscula solo como su primera palabra (`WUIEnvironment`). Los nombres que
  provienen de la API de la plataforma conservan su forma.
- Las palabras se separan como se escriben en inglés: un término escrito como dos palabras lleva una mayúscula por
  palabra (`deepLink`, no `deeplink`); un término establecido como una sola palabra se mantiene como una (`timestamp`,
  `username`, no `timeStamp`, `userName`).

```java
// correcto
private String deepLinkUrl = null;
private static final int REQUEST_CODE_BASE = 1000;

// incorrecto
private String deepLinkURL = null;
```

---

## 5. Nomenclatura de métodos

- Un método se nombra `{verb}()` o `{verb}{Noun}()` (`load()`, `getAppInfo()`, `setupWebViewClient()`, `initWebView()`),
  nunca `{noun}{Verb}()` (`webViewInit()`).
- Un método que reacciona a un evento o a un resultado se nombra `on{Event}()` (`onPageLoaded()`).
- Una lambda o función auxiliar local conserva un nombre simple en el contexto de su método y nunca repite el nombre del
  método.

---

## 6. Declaraciones e imports

- Un campo o variable local que se asigna una sola vez es `final`.
- Todo tipo se importa de forma explícita. Sin imports con comodín (`import java.util.*;`) y sin nombres completamente
  calificados en el código (`new java.util.HashSet<>()`), salvo para resolver una colisión de nombres.
- Los imports se agrupan por raíz (`android`, `androidx`, `java`, terceros) y se ordenan dentro de cada grupo.

---

## 7. Comparaciones

- `==` y `!=` solo para primitivos, enums y `null`.
- Los objetos y los strings se comparan con `equals()`; `Objects.equals(a, b)` cuando alguno de los lados puede ser
  `null`.

```java
// correcto
if ("camera".equals(type)) { ... }

// incorrecto
if (type == "camera") { ... }
```

---

## 8. Strings

La concatenación de strings lleva un espacio a cada lado de `+`: `"name: " + name`, nunca `"name: "+name`.

---

## 9. Comentarios

- Los comentarios siguen `specs-0.1.md` §8. El rótulo es una sola línea sobre un grupo de miembros o un bloque (`//
  Initialization`, `// Native bridge functions`).
- Las anotaciones dirigidas a una herramienta (`@SuppressLint(...)`, `@Override`) no son comentarios y están permitidas.
- Sin código comentado.

---

## 10. Paridad entre plataformas

Una clase que tiene una contraparte en el lenguaje de otra plataforma (ej: el mismo puente implementado en Java y en
Swift) conserva en ambas los mismos nombres de métodos públicos, los mismos parámetros y los mismos resultados, de modo
que quien la llama use un único contrato.

---

## Verificación

La salida vacía significa sin violaciones, salvo donde un comentario indique que la salida es una lista para revisión.

```bash
# §1 — indentación con espacios
grep -rnE "^ {2,}[^ *]" {scope} --include="*.java"

# §2 — líneas compuestas de espacios en blanco, espacios al final de línea, dos líneas en blanco consecutivas
grep -rnE "^[[:space:]]+$|[^[:space:]][[:space:]]+$" {scope} --include="*.java"
find {scope} -name "*.java" -exec awk '/^$/ && p ~ /^$/ {print FILENAME":"FNR} {p=$0}' {} +

# §3 — llaves de apertura en una línea propia
grep -rnE "^[[:space:]]*\{[[:space:]]*$" {scope} --include="*.java"

# §4 — identificadores con siglas en mayúscula (revisión: los nombres de la API de la plataforma son válidos)
grep -rnoE "\b[a-z]+[A-Za-z]*[A-Z]{2,}[a-z0-9]*[A-Za-z]*\b" {scope} --include="*.java" | grep -vE ":[A-Z_]+$"

# §6 — imports con comodín y nombres completamente calificados en el código
grep -rnE "^import .*\*;|(new|<|\(|, ) *java\.[a-z]+\.[A-Z]" {scope} --include="*.java"

# §7 — strings comparados con == o !=
grep -rnE "(==|!=) *\"|\" *(==|!=)" {scope} --include="*.java"

# §8 — concatenación sin espacios
grep -rnE "\"\+|\+\"" {scope} --include="*.java"

# §9 — comentarios (revisión: solo rótulos de una línea)
find {scope} -name "*.java" | xargs awk 'FNR==1{h=($0 ~ /^[[:space:]]*\/\*/)} h{if($0 ~ /\*\//)h=0; next} /^[[:space:]]*(\/\/|\/\*)/{print FILENAME":"FNR}'
```

## Revisión manual

- §2: sin líneas en blanco dentro del cuerpo de constructores y métodos.
- §4: siglas en camelCase y palabras separadas como se escriben en inglés (`deepLink`, `timestamp`).
- §5: los nombres de métodos siguen `{verb}{Noun}()` u `on{Event}()`.
- §6: los campos y variables asignados una sola vez son `final`.
- §9: los comentarios rotulan, nunca explican; sin código comentado.
- §10: los nombres públicos, parámetros y resultados coinciden con la contraparte de la otra plataforma.
