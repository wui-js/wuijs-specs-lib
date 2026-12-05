# JS pages

Reglas para las clases de página: el archivo `.js` de cada página HTML que compone fragmentos con `WUIBody`. Extienden y
restringen `js-0.2`; no lo repiten. Comparten con `js-fragments-0.3` los nombres `#htmlElements`, `#wuiComponents`,
`init()`, el prefijo `on{Evento}` y la ausencia de campos públicos, pero no su diccionario ni su orden: una página no
envía formularios ni abre modales, orquesta.

> Traducción de lectura. El texto normativo es `src/wui-js/specs/coding/js-pages-0.3.md`.

## 1. Rol

Hay **una sola clase de página por documento HTML**, y es el orquestador: resuelve el estado de la sesión, compone los
fragmentos, aplica el idioma y expone ese estado a las demás clases. Es una clase estática llamada `UI{Namespace}Page`,
y el nombre es el mismo en todas las páginas del proyecto: solo se carga una por documento, igual que con los fragmentos
homónimos (`js-fragments-0.3` §1).

Cada página expone solo lo que sus propios fragmentos necesitan. Una página con sesión expone `exit()`; una página de
acceso sin sesión no.

---

## 2. Estado: `#properties` y sus accesores

Todo el estado de la página vive en un único campo privado `#properties`, declarado con sus claves y valores iniciales a
la vista. No hay campos de estado sueltos.

```js
static #properties = {
	ui: "",
	os: null,
	hostEnv: null,
	lang: "",
	langs: [],
	langdata: {}
};
```

Cada clave tiene un `static get` que la retorna. Un `static set` se declara solo cuando otra clase debe poder escribir
esa clave; toda otra escritura ocurre dentro de la página, sobre `#properties`.

```js
static get lang() {
	return this.#properties.lang;
}

static get totpEnabled() {
	return this.#properties.totpEnabled;
}

static set totpEnabled(value) {
	this.#properties.totpEnabled = value;
}
```

`getProperties(...names)` es el punto de acceso que usan los fragmentos para leer varias claves a la vez. Delega en los
getters, así que una clave sin getter no es alcanzable desde fuera:

```js
static getProperties(...names) {
	const result = {};
	names.forEach(name => { result[name] = this[name]; });
	return result;
}
```

Desde un fragmento:

```js
// correcto
const { hostEnv, lang, langdata } = UIExamplePage.getProperties("hostEnv", "lang", "langdata");

// correcto: una sola clave, a través de su getter
const totpEnabled = UIExamplePage.totpEnabled;

// incorrecto: acceso directo a un campo privado de otra clase
const lang = UIExamplePage.#properties.lang;
```

---

## 3. Ciclo de vida

`init()` no recibe argumentos y ejecuta esta secuencia:

1. `#load()`: llena `#properties` leyendo el entorno, el almacenamiento local y los parámetros de la URL. Es una acción
   que la clase ordena, no una reacción: no lleva prefijo `on`.
2. Toma los datos de composición de la página (encabezados y fragmentos) de su layout (§6) y fija el `<head>` y el tema.
3. Compone los fragmentos con `WUIBody`, creado con `onCompleted` apuntando a `#onReady()`. Cada entrada de fragmento
   declara su `id` explícitamente, igual al `id` de la raíz de su `.htm`; nada lo deriva de la ruta.
4. `#onReady()`: reacciona al término de la composición: aplica el idioma con `setLang()` y desvanece la pantalla de
   carga.

El `#load()` de una página **no** es el `load()` de un fragmento. El fragmento llena sus elementos con valores que
cambian por sesión y puede exponerlo; la página llena su propio estado interno, una sola vez, y siempre es privado.

---

## 4. Orden de declaración

```
static #{constantes de ruta, de set de idioma y de timestamp}
static #properties
static #htmlElements
static #wuiComponents

get {property}()                        ← un getter por clave de #properties, en el orden de #properties
set {property}(value)                   ← justo después de su getter
getProperties(...names)

get{Thing}()                            ← lectores del almacenamiento, de la API y de la URL
set{Thing}()                            ← escritores del almacenamiento, del tema y del idioma

init()
#load()
#onReady()

{acciones de la página}                 ← navegación, descarga, confirmaciones, salida
```

Las acciones de la página cierran el archivo y se ordenan desde el punto de entrada hacia sus ramas, como el bloque de
envío de un fragmento.

---

## 5. Diccionario de verbos

Las páginas usan el diccionario de `js-fragments-0.3` §2 para todo lo que comparten (`init`, `get{Thing}`, `set{Thing}`,
`open{Thing}`, `download{Thing}`, `confirm{Action}`, `on{Event}`) y agregan estos, que existen solo en este nivel:

| Nombre canónico           | Significado                                                              |
| ------------------------- | ------------------------------------------------------------------------ |
| `getProperties(...names)` | Punto único de lectura múltiple del estado, para los fragmentos.         |
| `setData(storage, data)`  | Persiste datos en el almacenamiento local.                               |
| `setLang(lang, onLoad)`   | Carga un set de idioma y lo mezcla en `langdata`.                        |
| `setThemeColor(mode)`     | Fija el color de tema del documento.                                     |
| `is{State}(...)`          | Consulta booleana del estado, para una referencia declarativa `enabled`. |
| `#load()`                 | Llena `#properties`. Siempre privado.                                    |
| `#onReady()`              | Reacciona al término de la composición de fragmentos.                    |
| `exit()`                  | Cierra la sesión y abandona la página.                                   |

---

## 6. Nomenclatura de archivos

Patrón: `[{namespace}-]{group}.[html|js|json]`, dentro de `pages/{ui}/{group}/`. El directorio ya nombra la ui, así que
el archivo no la repite. `{namespace}`, cuando el proyecto define uno, es el prefijo de sus archivos. El `.json`, cuando
el proyecto lo usa, declara los encabezados y fragmentos de la página, de modo que el `.html` no los lleve en línea; la
página lo lee al iniciar. Es un dato (`json-0.1`): no contiene funciones. Una condición de una entrada que un valor JSON
no puede expresar la resuelve la clase de la página, en un único método privado que decide por el `id` del fragmento.

```
pages/desk/access/access.html / .js / .json
pages/desk/home/home.html / .js / .json
```

Un `[{namespace}-]{group}.css` en el mismo directorio se acepta solo cuando el diseño necesita estilos compartidos por
varios fragmentos exclusivos de esa página. En otro caso, los estilos van en el fragmento o en los estilos globales del
proyecto.

---

## Verificación

```bash
# §2 — campos estáticos públicos en clases de página
grep -rnE $'^\tstatic[[:space:]]+[A-Za-z_$][A-Za-z0-9_$]*[[:space:]]*(=|;)' {scope} --include="*.js"

# §3 — #load o #onReady con el prefijo equivocado
grep -rnE "static[[:space:]]+(async[[:space:]]+)?#(onLoad|ready)\(" {scope} --include="*.js"
```

## Revisión manual

- §1: una sola clase de página por documento, que expone solo lo que sus fragmentos necesitan.
- §2: cada clave de `#properties` tiene su getter; setters solo para claves que se escriben desde fuera.
- §3: `#load()` es una acción y `#onReady()` una reacción.
- §4: orden de declaración por fase.
- §6: el `.json` contiene sólo datos, y toda condición que no puede expresar vive en el método privado de la página,
  según el `id` del fragmento.
