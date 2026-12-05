# JavaScript — Componentes

Reglas para las clases de componente de una librería WUIJS: cada archivo `{prefix}-{component}-{version}.js` define una
clase `{Prefix}{Component}` (ej: `wui-button-0.1.js` define `WUIButton`). Extienden `js-0.2.md` y nunca lo repiten.

> Traducción de lectura. El texto normativo es `src/wui-js/specs/coding/js-components-0.2.md`.

## 1. Encabezado

Todo archivo de componente comienza con un encabezado JSDoc:

```js
/*
 * @file {prefix}-{component}-{version}.js
 * @class {Prefix}{Component}
 * @version {version}
 * @author {author} ({email})
 * @copyright {author} ({email})
 */
```

- `@file` es el nombre exacto del archivo y `@version` coincide con la versión que este contiene y con el campo `static
  version`.
- `@class` es el nombre exacto de la clase.

---

## 2. Lectura de propiedades mediante getters

En los métodos que no son getters ni setters, las propiedades se leen mediante su getter público (`this.hidden`), no
desde `this.#properties.hidden`.

- Aplica a las propiedades con getter y setter y a las que solo tienen getter.
- Las escrituras en una propiedad con solo getter van directamente a `#properties` (`this.#properties.sceneIndex = i`),
  ya que no hay un setter al cual delegar.
- Excepción: cuando el getter calcula un valor en vez de devolver el almacenado (ej: `get value()` lo lee de un
  `<select>` nativo), se usa `this.#properties.value` donde se necesita el valor almacenado.

```js
// correcto
const hidden = this.hidden;
box.className = `box ${this.boxAlign} ${this.openDirection}`;
if (this.sceneIndex !== null) {
	section.animate(this.sceneStep, this.sceneProgress);
}
this.#properties.sceneIndex = i;

// incorrecto
const hidden = this.#properties.hidden;
box.className = `box ${this.#properties.boxAlign} ${this.#properties.openDirection}`;
```

---

## 3. Validación de tipo en los setters

Un setter valida el tipo del valor recibido antes de asignarlo a `#properties`. Nunca da el tipo por supuesto.

```js
set hidden(value) {
	if (typeof (value) === "boolean") {
		this.#properties.hidden = value;
	}
}
```

Los callbacks opcionales aceptan una función o `null`:

```js
set onChange(value) {
	if (typeof (value) === "function" || value === null) {
		this.#properties.onChange = value;
	}
}
```

---

## 4. Verificación de instancia antes de operar sobre el DOM

Antes de usar propiedades o métodos de un elemento HTML, se verifica con `instanceof` que sea la instancia esperada.

```js
// correcto
if (input instanceof HTMLSelectElement) {
	input.setAttribute("multiple", "true");
}

// incorrecto
if (input) {
	input.setAttribute("multiple", "true");
}
```

---

## 5. Precarga de `#htmlElement`

Cuando un método usa `this.#htmlElement` más de una vez, lo asigna a una constante local al inicio del método. No hay
excepciones, incluido `#buildHtml()`.

```js
// correcto
const htmlElement = this.#htmlElement;
if (htmlElement instanceof HTMLDivElement) {
	htmlElement.classList.add("disabled");
}

// incorrecto
if (this.#htmlElement instanceof HTMLDivElement) {
	this.#htmlElement.classList.add("disabled");
}
```

---

## 6. Precarga de `#htmlElements`

Un método que usa dos o más claves de `#htmlElements`, o una clave más de una vez, las precarga con desestructuración al
inicio del método.

```js
// correcto
const { overlay, box } = this.#htmlElements;
overlay.classList.remove("hidden");
box.className = "box";

// incorrecto
this.#htmlElements.overlay.classList.remove("hidden");
this.#htmlElements.box.className = "box";
```

La única excepción es la creación condicional dentro de `#buildHtml()` (§7 [8]): cada clave se lee y se escribe una sola
vez en su propio bloque `if` (`if (!this.#htmlElements.box) { this.#htmlElements.box = ...; }`), por lo que conserva el
acceso directo. La excepción no exime a `#buildHtml()` de §5.

---

## 7. Estructura de la clase

Orden canónico de los miembros de una clase de componente, en dos tramos: primero lo que la clase ofrece para ser usada
(datos, accesores, construcción del HTML y los métodos de lectura `get*` y de escritura `set*`), luego su ciclo de vida
desde `init()`, en orden de ejecución. Es el mismo criterio de `js-fragments` §3. Los miembros que un componente no
necesita se omiten; el orden relativo de los demás se conserva. Un método privado con el mismo nombre que uno público va
inmediatamente después de él y toma su posición (`js-0.2.md` §10).

```
[header]
class {Prefix}{Component} {

	[1]  static data fields

	[2]  private instance fields

	[3]  static { }

	[4]  constructor()

	[5]  getters
	[6]  setters

	[7]  #loadHtml()
	[8]  #buildHtml()
	[9]  #initHtml()

	[10] public element access methods (getElement(), getBox(), ...)
	[11] private computation methods (#getSelectedOptions(), #getValue(), ..., #setValue()),
	     helpers (#getClientX(), ...), then #rafThrottle(), #runTransition(), #cancelTransition(),
	     #completeTransition()
	[12] setOptions()
	[13] #setStyle()
	[14] init()
	[15] #prepare()
	[16] #refreshView()
	[17] addOption(), #addSelectOption(), #addHtmlOption()
	[18] #loadBox()
	[19] clearOptions()
	[20] open(), close()
	[21] toggle(), cancel(), accept()
	[22] isOpen(), isEmpty(), isValid()
	[23] private observer methods (#addColorSchemeObserver(), ...)
	[24] destroy()
}
```

### [1] Campos de datos estáticos

En este orden:
- `static version`: la versión del componente como string.
- `static #defaults`: los valores por defecto de cada propiedad pública, en el orden de los getters.
- Otros datos estáticos inmutables (`static #icons`, `static #texts`, ...).
- Estado estático compartido (`static #active`, ...).

```js
static version = "0.1";
static #defaults = { ... };
static #icons = { ... };
static #active = null;
```

### [2] Campos de instancia privados

En este orden:
- `#properties = {}`: almacén plano de todas las propiedades de la instancia.
- `#htmlElement`: el elemento raíz del componente.
- `#htmlElements = { ... }`: los elementos hijo relevantes, con cada clave inicializada en `null`, en orden del DOM.
- Otro estado privado (`#targetValue`, `#cancelValue`, `#colorScheme`, ...).

```js
#properties = {};
#htmlElement;
#htmlElements = {
	input: null,
	opener: null,
	box: null
};
#targetValue;
```

### [3] `static { }`

Bloque opcional de inicialización estática. Registra listeners a nivel de clase (`document.addEventListener(...)`) o
construye estructuras derivadas de otros campos estáticos. Se ejecuta una sola vez, cuando se evalúa la clase.

- Reemplaza cualquier inicializador público o "protegido por convención" invocado a mano después de la clase
  (`{Prefix}{Component}._initClass()`).
- Todo campo estático que usa se declara antes que él, ya que los bloques estáticos se ejecutan en orden textual.

```js
static {
	document.addEventListener("keydown", event => { ... });
}
```

### [4] `constructor(properties = {})`

- Clona `#defaults` con `structuredClone()`.
- Asigna cada propiedad mediante su setter (`this[name] = ...`), tomando el valor recibido cuando existe.
- Inicializa el estado privado.
- Llama a `#initHtml()` al final. El constructor es el único que llama a `#initHtml()`.

```js
constructor(properties = {}) {
	const defaults = structuredClone({Prefix}{Component}.#defaults);
	Object.entries(defaults).forEach(([name, value]) => {
		this[name] = name in properties ? properties[name] : value;
	});
	this.#targetValue = null;
	this.#initHtml();
}
```

### [5] Getters

Un getter por cada propiedad pública, en el orden de `#defaults`. Devuelven el valor desde `#properties`.

### [6] Setters

Un setter por cada propiedad pública, en el orden de `#defaults`. Validan el tipo (§3) y pueden actualizar el DOM.

### [7] `#loadHtml()`

Lee el DOM existente y completa `#htmlElement` y `#htmlElements`. No crea elementos ni registra eventos. `#htmlElements`
se asigna como un literal de objeto completo, de modo que todas las claves se reasignan juntas.

```js
#loadHtml() {
	const selector = this.selector;
	this.#htmlElement = document.querySelector(selector);
	this.#htmlElements = {
		input: document.querySelector(`${selector} > input`),
		opener: document.querySelector(`${selector} > .opener`),
		box: document.querySelector(`${selector} > .box`)
	};
}
```

### [8] `#buildHtml()`

Crea los elementos que aún no existen, verificando cada uno antes (`if (!this.#htmlElements.box)`), y los agrega. No lee
el DOM para encontrar elementos ni registra eventos.

```js
#buildHtml() {
	const htmlElement = this.#htmlElement;
	if (htmlElement instanceof HTMLDivElement) {
		if (!this.#htmlElements.box) {
			this.#htmlElements.box = document.createElement("div");
			htmlElement.appendChild(this.#htmlElements.box);
		}
	}
}
```

Cuando la cantidad de elementos depende de hijos ya presentes en el DOM (un indicador por cada `.slide` existente),
itera esos hijos en vez de verificar claves, y vacía antes el contenedor con `innerHTML = ""` cuando es necesario.

Cualquier otro método privado que crea elementos se nombra `#build{Sustantivo}()` (`#buildButton()`, `#buildOption()`,
`#buildNodes()`), nunca `#create{Sustantivo}()`, `#make{Sustantivo}()` ni `#render{Sustantivo}()`.

### [9] `#initHtml()`

Llama a `#loadHtml()` y luego a `#buildHtml()`, sin otra lógica. Un componente sin nada que crear omite `#buildHtml()`,
y `#initHtml()` llama solo a `#loadHtml()`.

### [10] Métodos públicos de acceso a elementos

Devuelven referencias al elemento raíz o a elementos internos (`getElement()`, `getBox()`, `getInput()`). Sin efectos
secundarios.

### [11] Métodos privados de cálculo y auxiliares

Cálculos sobre el estado interno, sin cambios en el DOM (`#getSelectedOptions()`, `#getValue()`, `#getText()`), además
de escrituras internas de bajo nivel como `#setValue()`.

Un auxiliar (helper) es un método privado que resuelve una operación de apoyo para otros miembros de la clase (leer un
valor de un evento, resolver una opción desde varias fuentes, controlar un cuadro o una transición) sin conocer la
estructura que construye el componente. Existe sólo porque se usa desde más de un lugar o porque reemplaza código
duplicado; un bloque que se usa una vez queda en línea en su método. Es un método privado, nunca una función declarada
dentro de `init()` u otro método.

Van primero los métodos de cálculo, luego los auxiliares, y cierran el grupo los auxiliares de cuadro y de transición,
en este orden: `#rafThrottle()` (limita un manejador a una llamada por cuadro de animación), `#runTransition()`,
`#cancelTransition()` y `#completeTransition()`.

### [12] `setOptions()`

Reemplaza el conjunto completo de opciones: limpia, asigna y reconstruye, luego llama a `#refreshView()` y `close()`.

### [13] `#setStyle()`

Sincroniza las clases CSS del elemento raíz con el estado actual (ej: `disabled`). Se llama desde los setters y desde el
listener del esquema de color.

### [14] `init()`

Punto de entrada del ciclo de vida del componente: registra los listeners de la instancia, aplica el estado inicial al
DOM y habilita la interacción. Se llama una vez por instancia y nunca llama a `#initHtml()`.

### [15] `#prepare()`

Sincroniza el estado transitorio antes de abrir (`#targetValue`, `#cancelValue`, textos de botones) y llama a
`#refreshView()`.

### [16] `#refreshView()`

Actualiza la vista visible (texto, ícono) a partir del valor y las propiedades actuales. Se llama desde los setters,
`setOptions()` y `#prepare()`.

### [17] `addOption()`, `#addSelectOption()`, `#addHtmlOption()`

`addOption()` es el punto de entrada público; delega en los métodos privados que actualizan el elemento nativo y el DOM
visual.

### [18] `#loadBox()`

Sincroniza el estado visual de las opciones con la selección del elemento nativo. Se llama desde `open()`.

### [19] `clearOptions()`

Vacía las opciones y limpia el elemento nativo y el DOM visual.

### [20] `open()`, `close()`

Controlan la visibilidad del cuadro. `open()` llama a `#prepare()` y `#loadBox()`; `close()` limpia el estado de foco.

### [21] `toggle()`, `cancel()`, `accept()`

- `toggle()`: abre cuando está cerrado, cierra cuando está abierto.
- `cancel()`: restaura el valor del momento de la apertura y cierra.
- `accept()`: dispara `onChange` con el valor actual y cierra.

### [22] `isOpen()`, `isEmpty()`, `isValid()`

Predicados públicos. Devuelven un `boolean` y no tienen efectos secundarios.

### [23] Métodos privados de observadores

Configuran observadores del sistema o media queries (`#addColorSchemeObserver()`) y guardan su limpieza en un campo privado
para `destroy()`.

### [24] `destroy()`

Libera todos los recursos: cierra el componente, desconecta los observadores, elimina sus elementos del DOM y limpia
`#properties`.

---

## 8. Mensajes de consola

El método de consola sigue la severidad:

- `console.error()`: un error grave que impide terminar el proceso o producir un resultado.
- `console.warn()`: el proceso terminó y produjo un resultado, pero algo debe reportarse.
- `console.log()`: solo salida de depuración, condicionada a la propiedad `debug` de la clase.

No se usa ningún otro método de consola (`console.info()`, `console.debug()`, ...).

Formato, para los tres métodos: `WUIJS - {ClassName}: {description}`.

- `{ClassName}` es el nombre exacto de la clase.
- La descripción va en minúscula, salvo siglas (`JSON`, `CSS`, `URL`) y nombres propios.
- Un valor útil (URL, nombre, identificador, estado) se referencia con `${value}` en un template literal. El mensaje es
  un único string, sin argumentos adicionales.

```js
// correcto
console.error(`WUIJS - WUILanguage: JSON file ${url} could not be parsed: ${error}`);
console.warn(`WUIJS - WUIIcon: style sheet ${sheet.href} could not be read: ${error.message}`);
if (this.debug) {
	console.log(`WUIJS - WUIScrolly: section ${section.selector} initialized, height ${height}`);
}

// incorrecto
console.error("WUICookie error:", detail);
console.warn(`The style sheet could not be read: ${sheet.href}`, error);
console.log("ui import htm:", id, element);
```

Excepciones:

- Un cargador de recursos de la librería no es una clase: su formato es `WUIJS: {description}` (``console.error(`WUIJS:
  ${error.message}`)``).
- Una clase que reporta un estado HTTP a quien la llama lanza el número de estado (`throw response.status`). Es control
  de flujo para quien llama, no un mensaje de consola, y no sigue este formato.

---

## Verificación

La salida vacía significa sin violaciones, salvo donde un comentario indique que la salida es una lista para revisión.

```bash
# §2 — lecturas desde #properties (revisión: válido solo dentro de getters y setters, y para las escrituras y excepciones de §2)
grep -rnE "this\.#properties\." {scope} --include="*.js"

# §3 — setters (revisión: cada uno valida el tipo antes de asignar)
grep -rnE $'^\tset [[:alnum:]_]+\(value\)' {scope} --include="*.js"

# §5 — archivos con dos o más this.#htmlElement (revisión: dentro del mismo método sin constante local)
grep -rcE "this\.#htmlElement([^[:alnum:]_]|$)" {scope} --include="*.js" | awk -F: '$2 >= 2'

# §6 — acceso directo a claves de #htmlElements (revisión: fuera del patrón de creación de #buildHtml())
grep -rnE "this\.#htmlElements\.[[:alnum:]_]+" {scope} --include="*.js"

# §7 [8] — métodos privados que crean elementos sin el nombre #build{Sustantivo}()
grep -rnE "#(create|make|render)[A-Z][[:alnum:]_]*\(" {scope} --include="*.js"

# §7 — nombres de métodos de estructura con siglas en mayúscula (js-0.2.md §3.1)
grep -rnE "#(load|build|init)HTML\(|#add(HTML|SRC)[[:alnum:]_]*\(" {scope} --include="*.js"

# §8 — mensajes de consola fuera de formato
grep -rnE "console\.(log|warn|error|info|debug)\(" {scope} --include="*.js" | grep -vE "console\.(log|warn|error)\(\`WUIJS( - [A-Z][[:alnum:]_]+)?: "
```

## Revisión manual

- §1: el encabezado coincide con el nombre del archivo, el nombre de la clase y `static version`.
- §2, §3, §5, §6: las ocurrencias listadas son violaciones solo en los casos que describe cada regla.
- §4: toda operación sobre un elemento HTML está precedida por su verificación `instanceof`.
- §7: los miembros siguen el orden canónico; `#initHtml()` se llama solo desde el constructor e `init()` solo una vez.
- §8: cada `console.log()` está condicionado a `debug`, y `error`/`warn` corresponden a la severidad.
