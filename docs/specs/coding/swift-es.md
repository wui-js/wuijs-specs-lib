# Swift

Reglas generales para archivos fuente Swift (`.swift`).

> Traducción de lectura. El texto normativo es `src/wui-js/specs/coding/swift-0.1.md`.

## 1. Indentación

- La indentación usa un tabulador `\t` por nivel de anidamiento.
- Una sentencia dividida en varias líneas indenta sus líneas de continuación un nivel más que la sentencia.

---

## 2. Saltos de línea

- Una línea en blanco después del encabezado del archivo cuando existe y después del bloque de `import`.
- Una línea en blanco al inicio del cuerpo de un tipo, entre grupos de propiedades y entre miembros (inicializadores,
  métodos, tipos anidados).
- Sin líneas en blanco entre declaraciones del mismo grupo de propiedades.
- Sin líneas en blanco dentro del cuerpo de inicializadores, métodos y closures.
- Ninguna línea compuesta solo de espacios o tabuladores, sin espacios al final de la línea, nunca dos líneas en blanco
  consecutivas.

---

## 3. Llaves y sentencias

- La llave de apertura va al final de la línea que abre el bloque, nunca en una línea propia.
- Una sentencia por línea.
- Una salida anticipada puede quedar en una línea: `guard let self = self else { return }`.
- En un `switch`, cada `case` se indenta un nivel dentro del `switch`.

```swift
// correcto
switch type {
	case "camera":
		openCamera()
	default:
		break
}
```

---

## 4. Nomenclatura

- Tipos y protocolos en PascalCase. Propiedades, métodos, parámetros, constantes y variables locales en camelCase.
- Identificadores en inglés.
- Las siglas (`JSON`, `HTML`, `URL`, `HTTP`, `ID`, `UUID`) se escriben en camelCase forzado dentro de los
  identificadores propios del proyecto: solo la primera letra en mayúscula (`deepLinkUrl`, `requestUrl`, `tempUrl`). El
  nombre de un tipo conserva una sigla completa en mayúscula solo como su primera palabra (`WUIEnvironment`). Los
  nombres que provienen de la API de la plataforma conservan su forma (`URL`, `forHTTPHeaderField:`).
- Las palabras se separan como se escriben en inglés: un término escrito como dos palabras lleva una mayúscula por
  palabra (`deepLink`, no `deeplink`); un término establecido como una sola palabra se mantiene como una (`timestamp`,
  `username`, no `timeStamp`, `userName`).

```swift
// correcto
private var deepLinkUrl: String? = nil

// incorrecto
private var deepLinkURL: String? = nil
```

---

## 5. Nomenclatura de métodos

- Un método se nombra `{verb}()` o `{verb}{Noun}()` (`getAppInfo()`, `setupUserAgent()`, `initWebView()`), nunca
  `{noun}{Verb}()` (`webViewInit()`).
- Un método que reacciona a un evento o a un resultado se nombra `on{Event}()`. Los métodos delegados conservan los
  nombres que define el protocolo de la plataforma.
- Un closure o función anidada conserva un nombre simple en el contexto de su método (`read`, `finish`) y nunca repite
  el nombre del método.

---

## 6. Declaraciones

- `let` para todo valor que no se reasigna; `var` solo cuando el valor cambia.
- Los miembros internos del tipo son `private`.
- La anotación de tipo se escribe solo cuando la inferencia no entrega el tipo buscado.
- Los opcionales implícitamente desenvueltos (`WKWebView!`) solo para propiedades que se asignan durante la
  inicialización.

---

## 7. Opcionales y closures

- Los opcionales se desenvuelven con `if let`, `guard let` o `??`. No se usa el desenvolvimiento forzado (`value!`),
  salvo para valores que no pueden ser `nil` por construcción.
- Un closure escapante que usa `self` lo captura de forma débil (`[weak self]`) y lo desenvuelve al inicio con `guard
  let self = self else { return }`.

```swift
// correcto
webView.evaluateJavaScript(script) { [weak self] result, _ in
	guard let self = self else { return }
	self.handleResult(result)
}
```

---

## 8. Strings

Los strings se construyen con interpolación (`"\(name)/\(version)"`), no con `+`.

---

## 9. Comentarios

- Los comentarios siguen `specs-0.1.md` §8. El rótulo es una sola línea sobre un grupo de miembros: `// MARK: -
  Initialization`.
- Los atributos dirigidos al compilador (`@objc`, `@unchecked Sendable`) no son comentarios y están permitidos.
- Sin código comentado.

---

## 10. Organización y paridad

- Cada conformidad a un protocolo se declara en su propia `extension {Type}: {Protocol}`, después del cuerpo del tipo,
  en el orden en que el tipo las adopta.
- Un tipo que tiene una contraparte en el lenguaje de otra plataforma (ej: el mismo puente implementado en Swift y en
  Java) conserva en ambos los mismos nombres de métodos públicos, los mismos parámetros y los mismos resultados.

---

## Verificación

La salida vacía significa sin violaciones, salvo donde un comentario indique que la salida es una lista para revisión.

```bash
# §1 — indentación con espacios
grep -rnE "^ {2,}[^ *]" {scope} --include="*.swift"

# §2 — líneas compuestas de espacios en blanco, espacios al final de línea, dos líneas en blanco consecutivas
grep -rnE "^[[:space:]]+$|[^[:space:]][[:space:]]+$" {scope} --include="*.swift"
find {scope} -name "*.swift" -exec awk '/^$/ && p ~ /^$/ {print FILENAME":"FNR} {p=$0}' {} +

# §3 — llaves de apertura en una línea propia
grep -rnE "^[[:space:]]*\{[[:space:]]*$" {scope} --include="*.swift"

# §4 — identificadores con siglas en mayúscula (revisión: los nombres de la API de la plataforma son válidos)
grep -rnoE "\b(let|var|func) [a-z]+[A-Za-z]*[A-Z]{2,}[A-Za-z0-9]*" {scope} --include="*.swift"

# §7 — desenvolvimiento forzado (revisión: válido solo cuando nil es imposible por construcción)
grep -rnE "[]A-Za-z0-9_)]!\.|[]A-Za-z0-9_)]! *$" {scope} --include="*.swift"

# §8 — concatenación de strings
grep -rnE "\" *\+|\+ *\"" {scope} --include="*.swift"

# §9 — comentarios (revisión: solo rótulos de una línea)
grep -rnE "^[[:space:]]*//" {scope} --include="*.swift" | grep -v "// MARK: - "
```

## Revisión manual

- §2: sin líneas en blanco dentro del cuerpo de inicializadores, métodos y closures.
- §4: siglas en camelCase y palabras separadas como se escriben en inglés (`deepLink`, `timestamp`).
- §5: los nombres de métodos siguen `{verb}{Noun}()` u `on{Event}()`.
- §6: los valores que no se reasignan son `let`; los miembros internos son `private`.
- §7: los closures escapantes que usan `self` lo capturan de forma débil.
- §9: los comentarios rotulan, nunca explican; sin código comentado.
- §10: los nombres públicos, parámetros y resultados coinciden con la contraparte de la otra plataforma.
