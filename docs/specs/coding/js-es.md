# JS

Reglas generales para JavaScript. Aplican a todo archivo `.js` del alcance del proyecto. Una spec `js-{uso}` las
extiende o restringe para un tipo de archivo; la cabecera del archivo, cuando un tipo de archivo la tiene, la define su
spec de uso.

> Traducción de lectura. El texto normativo es `src/wui-js/specs/coding/js-0.2.md`.

## 1. Indentación

La indentación usa el carácter tabulador `\t`.

---

## 2. Saltos de línea

- El separador es **una sola línea en blanco, nunca dos o más seguidas**, en cualquier parte del archivo.
- Una línea en blanco después de la cabecera, cuando el archivo la tiene.
- Una línea en blanco al inicio del cuerpo de una clase.
- Ninguna línea en blanco entre declaraciones de una misma sección: campos estáticos consecutivos, campos privados de
  instancia consecutivos, constantes consecutivas del mismo grupo.
- Una línea en blanco entre secciones (por ejemplo, campos estáticos y campos de instancia) y entre miembros:
  constructor, getters, setters y métodos.
- Ninguna línea en blanco dentro de un cuerpo: constructor, getter, setter, método o función.
- Los nombres de clase, constructores, getters, setters y métodos comienzan en su propia línea.

```js
// correcto
class UIExample {

	static #path = "/api/example";
	static #active = null;

	static #htmlElements = {
		version: document.querySelector("#exampleForm .version")
	};

	static init() {
		const x = 1;
		const y = 2;
		return x + y;
	}

	static reset() {
		this.#active = null;
	}
}

// incorrecto
class UIExample {
	static #path = "/api/example";

	static #active = null;
	static init() {
		const x = 1;

		return x;
	}
	static reset() { this.#active = null; }
}
```

---

## 3. Nomenclatura de identificadores

Los identificadores (variables, parámetros, funciones, métodos, propiedades) van en inglés y en camelCase. Las clases en
PascalCase.

```js
// correcto
const selectedCount = options.querySelectorAll(".option.selected").length;

// incorrecto
const cantidadSeleccionados = options.querySelectorAll(".option.selected").length;
```

### 3.1. Siglas

Las siglas (`JSON`, `HTML`, `CSS`, `URL`, `XML`, `HTTP`, `DOM`, `SVG`, `ID`, `API`, `UUID`, `URI`, ...) dentro de
propiedades, constantes, variables, funciones y métodos, públicos o privados, se escriben en camelCase forzado: solo la
primera letra en mayúscula, el resto en minúscula.

Esta regla no aplica a los nombres de clase en un caso: un nombre de clase conserva una sigla completamente en mayúscula
solo cuando es la primera palabra del nombre (`WUIButton`, `UIHome`). En cualquier otra posición de un nombre de clase,
la sigla también se fuerza a camelCase.

```js
// correcto
responseJson()
#loadHtml()
static validateUrl(url) { ... }
class WUIButton { ... }
class WUIPluginFormHttp { ... }

// incorrecto
responseJSON()
#loadHTML()
static validateURL(url) { ... }
class WUIPluginFormHTTP { ... }
```

### 3.2. Límites de palabra

Las palabras se separan como se escriben en inglés: un término escrito como dos palabras lleva una mayúscula por
palabra. Un término establecido en inglés como una sola palabra se mantiene como una sola, aunque pudiera descomponerse.

Combinado con §3.1, una sigla dentro de un nombre compuesto es una palabra más: `deepLinkUrl` (deep + link + URL).

```js
// correcto
const deepLink = parseDeepLink(url);
const deepLinkUrl = deepLink.url;
const timestamp = Date.now();
const username = form.username.value;
const checkbox = form.querySelector("input[type=checkbox]");

// incorrecto: un término de dos palabras escrito como una
const deeplink = parseDeepLink(url);
const deeplinkUrl = deeplink.url;

// incorrecto: un término de una palabra separado en dos
const timeStamp = Date.now();
const userName = form.userName.value;
const checkBox = form.querySelector("input[type=checkbox]");
```

---

## 4. Nomenclatura de funciones y métodos

### 4.1. `{verbo}()` o `{verbo}{Sustantivo}()`

Toda función y método, público o privado, comienza con un verbo que nombra la acción. El sustantivo, cuando lo hay, va
después del verbo, nunca antes.

```js
// correcto
static getProperty(name) { ... }
static setLang(lang, onLoad) { ... }
static goPage(target) { ... }
static goBack() { ... }
static selectPlan(plan) { ... }

// incorrecto: sustantivo antes del verbo
static planSelect(plan) { ... }

// incorrecto: no es un verbo
static back() { ... }

// incorrecto: verbo y partícula fusionados, no verbo + sustantivo
static signout() { ... }
```

Los getters y setters se nombran según la propiedad que exponen; esta regla no les aplica.

Un método público publicado antes de que el proyecto adoptara esta spec conserva su nombre cuando renombrarlo obligaría
a cambiar a sus consumidores. El proyecto lista cada uno de esos nombres como excepción en su `CODING.md`. Los métodos
nuevos y todo método privado siguen la regla.

### 4.2. `on{Evento}` para reacciones

Una función o método se llama `on{Evento}` cuando reacciona a algo que ya ocurrió: el resultado de una operación
asíncrona, un callback de componente, el término de un proceso externo. No lleva el prefijo `on` cuando el código mismo
decide y ordena la acción. Es la única excepción a §4.1: `{Evento}` no es un sustantivo sobre el que opera el método,
sino el resultado que dispara la reacción.

```js
// correcto: reacciona al término de la composición
body: new WUIBody({ onCompleted: () => { this.#onReady(); } })
static #onReady() { ... }

// correcto: reacciona al resultado de un submit ya enviado
static #onSuccess(data) { ... }
static #onInvalid(validations) { ... }

// correcto: una acción que ordena el código, sin "on"
static async #submit() { ... }
static #validate(values) { ... }
```

### 4.3. Funciones internas

Una función declarada dentro de un método o de otra función (`const name = () => { ... }`) sigue §4.1 y §4.2. Su nombre
ya está acotado por la función que la contiene, así que se mantiene simple y nunca repite el nombre de su padre.

```js
// correcto
static #openMessage(type) {
	const onClose = () => { form.validation.focusFirstInput(); };
	...
}

static #loadOptions(options) {
	const addOption = option => { ... };
	options.forEach(addOption);
}

// incorrecto: repite el nombre del padre
static #openMessage(type) {
	const onOpenMessageClose = () => { ... };
	...
}

static #loadOptions(options) {
	const loadOptionsAdd = option => { ... };
	...
}
```

---

## 5. Declaraciones

- `const` para toda variable que no se reasigna.
- `let` solo cuando el valor cambia después de la declaración.
- `var` no se usa.

Las declaraciones van al inicio del bloque, o tan pronto como estén disponibles las dependencias que las construyen, en
este orden:

1. Valores `const`.
2. Funciones `const`.
3. Valores `let`.

```js
// correcto
const { form } = this.#wuiComponents;
const onClose = () => { form.validation.focusFirstInput(); };
let validations = [];

// incorrecto: let antes que const, función mezclada
let validations = [];
const onClose = () => { form.validation.focusFirstInput(); };
const { form } = this.#wuiComponents;
```

Cuando una declaración depende de otra, va justo después de la que necesita, manteniendo el orden interno de cada grupo.

```js
// correcto: endValue depende de iniValue
const iniValue = parseInt(input.value);
let endValue = iniValue + parseInt(dragDiffX / 40);
```

---

## 6. Comparaciones estrictas

Siempre `===` y `!==`, nunca `==` y `!=`.

```js
// correcto
if (input.getAttribute("style") !== null) { ... }
if (callback === null) { ... }

// incorrecto
if (status == "success") { ... }
if (callback == null) { ... }
```

### 6.1. `typeof`

`typeof` se escribe con su operando entre paréntesis: `typeof (value)`.

```js
// correcto
if (typeof (value) === "string") { ... }

// incorrecto
if (typeof value === "string") { ... }
```

---

## 7. Callbacks sin envoltorios

Un callback que se puede pasar directamente no se envuelve en una función intermedia.

```js
// correcto
mediaQuery.addEventListener("change", callback);
mediaQuery.removeEventListener("change", callback);

// incorrecto
const onChange = () => { callback(); };
mediaQuery.addEventListener("change", onChange);
mediaQuery.removeEventListener("change", onChange);
```

---

## 8. Clases condicionales

Una clase que depende de una condición se asigna con `classList.toggle()` y la condición como segundo argumento, nunca
con un `if`/`else` o un ternario que llame a `add()` y `remove()`.

```js
// correcto
element.classList.toggle("selected", isSelected);

// incorrecto
if (isSelected) {
	element.classList.add("selected");
} else {
	element.classList.remove("selected");
}

// incorrecto
isSelected ? element.classList.add("selected") : element.classList.remove("selected");
```

---

## 9. Propiedades abreviadas

Una propiedad de un literal de objeto cuyo valor es una variable del mismo nombre se escribe en forma abreviada.

```js
// correcto
const options = { onClose };
Date.prototype.wuiSetDefaults({ dateFormat, timeFormat, datetimeFormat: `${dateFormat} ${timeFormat}` });

// incorrecto
const options = { onClose: onClose };
Date.prototype.wuiSetDefaults({ dateFormat: dateFormat, timeFormat: timeFormat });
```

---

## 10. Miembros público y privado con el mismo nombre

Un método privado con el mismo nombre que uno público va inmediatamente después de él, sin otro método entre ambos. El par
ocupa la posición que la estructura de la clase asigna al método público.

```js
// correcto
addOption(option) {
	...
}

#addOption(option) {
	...
}

removeOption(id) {
	...
}

// incorrecto
#addOption(option) {
	...
}

addOption(option) {
	...
}
```

El método público va primero porque es el punto de entrada y el que se ejecuta primero; el privado es su paso o su
implementación, así que la clase se lee desde lo que ofrece hasta cómo lo hace. Un método privado que sirve a uno público
con otro nombre sigue el orden de su propio rol, no esta regla.

---

## Verificación

```bash
# §1 — indentación con espacios
grep -rnE "^( {2}| {4})" {scope} --include="*.js"

# §2 — dos o más líneas en blanco consecutivas
find {scope} -name "*.js" | xargs awk 'FNR==1{b=0} /^[ \t]*$/{if(b){print FILENAME":"FNR}; b=1; next} {b=0}'

# §5 — var
grep -rnE "(^|[^[:alnum:]_.])var[[:space:]]+[A-Za-z_$]" {scope} --include="*.js"

# §6 — comparaciones no estrictas
grep -rnE "[^=!<>]==[^=]|[^!]!=[^=]" {scope} --include="*.js"

# §6.1 — typeof sin paréntesis
grep -rnE "(^|[^[:alnum:]_])typeof[[:space:]]+[^([:space:]]" {scope} --include="*.js"

# §8 — add()/remove() de la misma clase en las ramas de un mismo if/else o ternario
find {scope} -name "*.js" | xargs awk 'FNR==1{p1=p2=p3=""} match($0,/classList\.(add|remove)\("[^"]+"\)/){s=substr($0,RSTART,RLENGTH); t=s; sub(/classList\.(add|remove)/,"",t); t="classList." (s ~ /\.add/ ? "remove" : "add") t; w=p1 "\n" p2 "\n" p3; if ((index(w,t) && w ~ /}[[:space:]]*else[[:space:]]*\{/) || (index($0,t) && $0 ~ /\?/)) print FILENAME":"FNR} {p3=p2; p2=p1; p1=$0}'

# §9 — propiedades escritas como clave: clave
grep -rnE "([{,][[:space:]]*|^[[:space:]]+)([A-Za-z_$][A-Za-z0-9_$]*): \2[[:space:]]*(,|}|$)" {scope} --include="*.js"

# §10 — método privado que no está inmediatamente después del público del mismo nombre
find {scope} -name "*.js" | xargs awk 'function flush(  n) {for (n in pub) if (n in prv && prv[n] != pub[n] + 1) print last":"pl[n]; delete pub; delete prv; delete pl} FNR==1{if (NR>1) flush(); last=FILENAME; i=0} match($0,/^\t(static )?#?[A-Za-z_$][A-Za-z0-9_$]*\(.*\) \{$/){s=$0; sub(/^\t(static )?/,"",s); sub(/\(.*/,"",s); i++; if (substr(s,1,1)=="#") {prv[substr(s,2)]=i; pl[substr(s,2)]=FNR} else pub[s]=i} END{flush()}'
```

## Revisión manual

- §2: líneas en blanco entre secciones y miembros, y ninguna dentro de los cuerpos.
- §3, §3.1 y §3.2: formas de los identificadores, de las siglas y de los límites de palabra.
- §4: el verbo nombra lo que hace el método; `on{Evento}` es una reacción y no una acción ordenada; las funciones
  internas no repiten el nombre de su padre.
- §5: orden de las declaraciones dentro de cada bloque.
- §7: callbacks envueltos sin necesidad.
- §8: clases condicionales asignadas con `if`/`else` cuyos `add()` y `remove()` están a más de 3 líneas, o con nombres de clase variables. Una cadena `else if` con más de dos resultados no es una violación.
- §10: un método privado con el mismo nombre que uno público es un paso de él; el que hace otro trabajo se renombra.
