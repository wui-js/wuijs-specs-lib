# JS fragments

Reglas para las clases de fragmento: el archivo `.js` de cada fragmento, el trío `.htm`/`.css`/`.js` que una página
compone con `WUIBody`. Extienden y restringen `js-0.2`; no lo repiten. Las clases de página siguen `js-pages-0.3`.

Una clase de fragmento es una clase estática: nunca se instancia, y todos sus campos y métodos son `static`.

> Traducción de lectura. El texto normativo es `src/wui-js/specs/coding/js-fragments-0.3.md`.

## 1. Homogeneidad

Una acción, un nombre. Dos métodos que hacen lo mismo, o casi lo mismo, en clases distintas tienen el mismo nombre.

**La visibilidad no es parte del nombre.** `open()` y `#open()` son el mismo nombre para esta regla: la raíz la fija §2
(diccionario), y el `#` se decide después, por separado, en §4 (visibilidad). Un método no cambia de nombre cuando
cambia su visibilidad, ni recibe un nombre distinto por ser privado.

**Las clases homónimas no comparten contrato.** Dos clases con el mismo nombre en interfaces de usuario distintas (por
ejemplo `admin`, `desk`, `public`, `mobile`) atienden requisitos distintos, y solo una de ellas se carga por página. No
se les exige exponer los mismos métodos públicos. La homogeneidad se verifica dentro de cada clase y contra el
diccionario, nunca entre homónimas.

---

## 2. Diccionario canónico de verbos

| Fase          | Nombre canónico            | Significado                                                      |
| ------------- | -------------------------- | ---------------------------------------------------------------- |
| Ciclo de vida | `init()`                   | Inicializa los componentes y fija lo invariante por sesión.      |
|               | `init{Component}()`        | Reinicializa un componente tras una composición externa.         |
|               | `load()`                   | Llena los valores que pueden cambiar por sesión.                 |
| Consulta      | `get{Thing}()`             | Retorna un valor o un componente. Sin efectos secundarios.       |
|               | `getValues()`              | Retorna los valores actuales de los campos que el usuario puede editar.|
|               | `getValuesChanged()`       | Retorna si esos valores difieren de los guardados.               |
|               | `getValuesFilled()`        | Retorna si algún campo editable no está vacío.                   |
| Composición   | `addHtml(html, options)`   | Inyecta markup de otro fragmento en el fragmento anfitrión.      |
|               | `set{Thing}(value)`        | Fija un valor en un control, sin más consecuencias.              |
| Apertura      | `open()` / `close()`       | Abre y cierra el modal propio del fragmento.                     |
|               | `open{Thing}()`            | Abre un modal de otro fragmento (`openMessage`, `openVerify`).   |
|               | `close{Thing}()`           | Cierra un elemento subordinado (`closePickers`).                 |
| Navegación    | `goPage()` / `goBack()`    | Cambia de página y vuelve atrás.                                 |
|               | `goTab()`                  | Cambia de pestaña.                                               |
| Selección     | `select{Thing}(...)`       | Reacciona a una elección del usuario y ejecuta su consecuencia.  |
| Validación    | `validate(values)`         | Valida localmente y retorna las claves de validación fallidas.   |
|               | `validate{Thing}()`        | Validación parcial de un campo o grupo específico.               |
| Botones       | `enableSubmitButton(bool)` | Habilita el botón de envío.                                      |
|               | `enableAcceptButton(bool)` | Habilita el botón de aceptar de un modal.                        |
|               | `enableControls(bool)`     | Habilita dos o más controles interactivos de cualquier tipo.     |
|               | `lockSubmitButton(bool)`   | Alterna el ícono de carga del botón de envío.                    |
|               | `lockAcceptButton(bool)`   | Lo mismo para el botón de aceptar.                               |
| Envío         | `verify{Thing}()`          | Envío que solicita o comprueba una verificación (`verifyEmail`). |
|               | `submit()`                 | Envío a la API, o despacho entre las ramas de envío.             |
|               | `submit{Flow}()`           | Una rama de envío específica cuando `submit()` despacha.         |
|               | `confirm{Action}(code)`    | Rama de envío que requiere una confirmación previa del usuario.  |
|               | `download{Thing}()`        | Descarga un archivo generado o remoto.                           |
| Reacción      | `on{Event}(...)`           | Reacciona a un resultado que ya ocurrió.                         |
| Limpieza      | `reset()`                  | Devuelve el fragmento a su estado inicial.                       |

Nombres prohibidos por duplicar uno canónico: `enableButton`, `enableButtons`, `enableAllButtons`, `enable`, `prepare`,
`setup`, `signin`, `signout`.

---

## 3. Orden de declaración

En dos tramos, **no por visibilidad**: primero lo que la clase ofrece para ser usada (datos, accesores, formateadores,
los métodos de lectura `get*`, la construcción de su estructura y los métodos de escritura `set*`), luego su ciclo de
vida desde `init()`, en orden de ejecución. Es el mismo criterio de `js-components` §7. Las fases que no aplican se
omiten; el orden relativo de las que sí aplican nunca cambia.

```
static #{constantes de ruta y de clave}
static #{campos de estado}
static #htmlElements
static #wuiComponents

get {field}()                             ← accesores: primer bloque de funciones
set {field}()

#{value}Icon()                            ← formateadores puros usados por los componentes
#{value}Cell()
#{value}Text()
#{value}Label()

get*()                                    ← todos los get, públicos y privados, en un solo bloque
is*()                                     ← predicados de lectura
#read{Thing}()                            ← lee el valor de un elemento

addHtml()
#build{Thing}()                           ← crea elementos, aunque lo llame open() o init()
#print{Thing}()                           ← escribe datos en la vista
#fill{Thing}()
#store{Thing}()                           ← escribe los datos de la vista en el estado
set{Thing}()

init()                                    ← inicio del ciclo de vida
init{Component}()
load()
#load{Thing}()
refresh()                                 ← recarga solicitada desde fuera

open()
close()
close{Thing}()
go*()
select*()
add*()                                    ← operaciones públicas que invocan otras unidades
remove*()
clear()
next()
expand*()
collapse*()
save*()

#openMessage()
#open{Thing}()

#validate()
#validate{Thing}()

#enable*()
#lock*()

verify{Thing}()
#submit()
#submit{Flow}()
#send()
#confirm{Action}()
#remove{Thing}()                          ← acciones que confirma el usuario
#save{Thing}()
#leave()
#apply{Thing}()
#download{Thing}()

#onError()
#onInvalid()
#onSuccess()
#on{Other}()

reset()
focus()                                   ← lo llama el padre tras reset() cuando se muestra el fragmento
```

**Un accesor se ubica por su forma, no por su nombre.** Todo accesor `get`/`set` va en el primer bloque de funciones,
aun cuando su nombre no comience con `get`/`set`: `static get loadStart()` es un accesor, no una acción de la fase
`get*`, que agrupa métodos como `getComponent()`.

**`remove*` y `save*` se ubican por visibilidad.** Uno público es una operación que invocan otras unidades y va junto a
`open()` (§4); uno privado es una rama del flujo de envío y va junto a `#submit()`.

**Todo método tiene un lugar.** Un nombre que no corresponde a ninguna fase de esta lista es un hallazgo: se renombra a
la familia que describe lo que hace.

Dentro del bloque de envío el orden va del punto de entrada a sus ramas. Cuando el botón dispara `#submit()` y este
despacha, `#submit()` va primero; cuando el botón dispara `#confirm{Action}()` y ese método termina llamando a
`#submit()`, `#confirm{Action}()` va primero.

Los campos de estado (banderas que guardan el paso de un callback, la versión de un documento en curso) se declaran
antes de `#htmlElements`, agrupados sin líneas en blanco entre ellos. `#saved` (§9) es uno de ellos.

Desde `init()`, la lectura de arriba abajo sigue el orden de ejecución: lo que ocurre cuando se importa el fragmento,
luego cuando se abre, luego cuando se envía, y al final lo que reacciona al resultado. `reset()` cierra el archivo
porque lleva la clase de vuelta a su punto de partida. Los métodos `get*` forman un solo bloque, sin separar públicos de
privados, como aplicación directa de §1: `#getValues()` y `#getValuesChanged()` (§9) pertenecen a él.

---

## 4. Visibilidad

Ningún campo es público. El estado de un fragmento siempre se lee y se escribe a través de un método.

Un método es público **si y solo si** se llama desde fuera de su propio archivo. Además de otro archivo `.js`, cuentan
como llamada externa:

- el markup de una página o de un fragmento (`.html`, `.htm`);
- una referencia declarativa al método en los datos de composición de la página (un `done`, `enabled` u `onClick` que
  nombra una clase y un método);
- un archivo de idioma, cuando el texto traducido incluye un `href="javascript:..."`;
- una clase de otro módulo que está declarada como consumidora, aunque aún no exista: el método se documenta como API
  declarada y no se hace privado por falta de llamadores.

Todo lo demás es privado (`#`). Un método privado sin llamadores es código muerto y se elimina.

---

## 5. `init()` y `load()`

`init()` inicializa los componentes WUI de la clase y fija lo que es invariante durante la sesión o necesita una
configuración inicial: campos ocultos, listeners del DOM, callbacks de componentes. Las opciones de estilo de un
componente van en su constructor, nunca asignando `className` después.

`load()` llena los elementos (formularios, switches, listas) con los valores que pueden cambiar entre sesiones o entre
aperturas: datos del usuario, plan contratado, políticas aceptadas.

Cuando la carga inicial se necesita al inicio, `init()` llama a `load()`. La visibilidad de `load()` la decide §4, no
esta regla: pública si el fragmento padre también la llama, privada si solo la llama `init()`.

```js
static init() {
	const { form } = this.#wuiComponents;
	form.init();
	this.load();
}

static load() {
	const { user } = UIExamplePage.getProperties("user");
	const { enabledSwitch } = this.#wuiComponents;
	enabledSwitch.activated = user.totpEnabled;
}
```

Un fragmento con detección de cambios (§9) termina `load()` fijando `#saved` y deshabilitando el botón de envío.

---

## 6. Composición entre fragmentos

Un fragmento **anfitrión** (un formulario de acceso, un formulario de registro) recibe fieldsets de otros fragmentos. El
contrato de composición es fijo:

| Método                     | Implementado por | Llamado por                               |
| -------------------------- | ---------------- | ----------------------------------------- |
| `getForm()`                | el anfitrión     | el fieldset, para reutilizar el `WUIForm` |
| `addHtml(html, options)`   | el anfitrión     | el fieldset, para inyectar su markup      |
| `initForm()`               | el anfitrión     | el fieldset, tras inyectar su markup      |
| `enableSubmitButton(bool)` | el anfitrión     | el fieldset, cuando cambia su validez     |

Estos cuatro son la única forma aceptada de que una clase exponga un componente WUI y su DOM a otra clase: el fieldset
es parte del mismo formulario, no un observador externo.

Un callback que el fragmento anfitrión debe recibir se instala mediante un método, nunca mediante un campo público:

```js
// correcto
static #onSelect = null;

static setOnSelect(callback) {
	this.#onSelect = callback;
}

// incorrecto: campo público
static onSelect = null;
```

---

## 7. Formulario con validación

Los fragmentos que envían un formulario a una API implementan los métodos de §2 en el orden de §3.

### 7.1. `#validate(values)`

Recibe los valores del formulario y retorna un arreglo de strings con las claves de validación fallidas. Las mismas
reglas que el backend.

```js
static #validate(values) {
	const validations = [];
	if (values.email === "") validations.push("emailEmpty");
	else if (!values.email.wuiValidateEmail()) validations.push("emailFormat");
	return validations;
}
```

### 7.2. `#openMessage(type, validations)`

Centraliza los mensajes que se muestran al usuario a través del fragmento de mensajes del proyecto. Tipos estándar:
`"invalid"`, `"error"`, `"responseError"`, `"success"`.

```js
static #openMessage(type, validations = []) {
	const { form } = this.#wuiComponents;
	const onClose = () => { form.validation.focusFirstInput(); };
	const options = { onClose };
	if (type === "responseError") { type = "error"; options.text = ...; options.onAccept = onClose; }
	else if (type === "error") { options.text = ...; options.onAccept = onClose; }
	else if (type === "invalid") { options.detail = ...; }
	else if (type === "success") { options.text = ...; options.onAccept = () => { ... }; }
	UIExampleMessage.open(type, options);
}
```

### 7.3. `#enableSubmitButton(enabled)` y `#lockSubmitButton(locked)`

`#enableSubmitButton` controla la interactividad; `#lockSubmitButton` alterna el ícono de carga mientras la solicitud
está en curso. Son independientes. El parámetro no tiene valor por defecto: todo punto de llamada pasa el argumento
explícitamente, así que un valor por defecto sería código muerto.

```js
static #enableSubmitButton(enabled) {
	const { submitButton } = this.#wuiComponents;
	submitButton.enabled = enabled;
}

static #lockSubmitButton(locked) {
	const { submitButton } = this.#wuiComponents;
	const icon = submitButton.getIcon();
	submitButton.locked = locked;
	if (locked) {
		icon.classList.remove("hidden");
		icon.wuiFadein();
	} else {
		icon.wuiFadeout();
	}
}
```

Cuando dos o más controles se habilitan juntos (botones de proveedores, un selector de avatar junto al botón de envío),
el método es `#enableControls(enabled)` y opera sobre todos ellos.

### 7.4. `#submit()`

Un método `async`. Secuencia estándar:

1. Obtener las propiedades de contexto y los valores del formulario.
2. Ejecutar la validación local.
3. Limpiar el estado del formulario (`clearInputs`, `closeKeyboard`).
4. Deshabilitar el botón (`#enableSubmitButton(false)`) y encender su ícono de carga (`#lockSubmitButton(true)`).
5. Si hay validaciones locales: delegar en `#onInvalid` y detenerse.
6. `try`: enviar a la API y procesar la respuesta con `switch (status)`, delegando en la tríada de §7.5.
7. `catch {}`: delegar en `#onError("responseError")`.
8. Al final, fuera del `if`/`try`: `#lockSubmitButton(false)`.

`case undefined` es obligatorio y comparte su cuerpo con `case "error"`. Cubre una respuesta sin `status` (una falla
inesperada del servidor, un JSON malformado): sin él, el `switch` no coincide con ningún `case` y el flujo se queda
colgado, con el botón bloqueado y sin mensaje para el usuario.

`#lockSubmitButton(false)` siempre va envuelto en `setTimeout(..., 100)`. `#lockSubmitButton(true)` inicia
`icon.wuiFadein()`; si la respuesta llega, o falla, antes de que esa animación termine, un `wuiFadeout()` inmediato se
superpone al fade-in en curso y el ícono parpadea. El retardo de 100 ms deja terminar el fade-in.

```js
static async #submit() {
	const { form } = this.#wuiComponents;
	const values = form.validation.getInputValues();
	const validations = this.#validate(values);
	form.closeKeyboard();
	form.validation.clearInputs();
	this.#enableSubmitButton(false);
	this.#lockSubmitButton(true);
	if (validations.length > 0) {
		this.#onInvalid(validations);
	} else {
		try {
			const { status, validations } = await form.http.submitJson(this.#submitUrl);
			switch (status) {
				case undefined:
				case "error": this.#onError("error"); break;
				case "unauthorized": UIExamplePage.exit(); break;
				case "invalid": this.#onInvalid(validations); break;
				case "success": this.#onSuccess(values); break;
			}
		} catch {
			this.#onError("responseError");
		}
	}
	setTimeout(() => {
		this.#lockSubmitButton(false);
	}, 100);
}
```

### 7.5. Tríada de reacción obligatoria

Toda clase con un `submit*()` implementa:

| Método                    | Obligatorio                                            |
| ------------------------- | ------------------------------------------------------ |
| `#onError(type)`          | Siempre.                                               |
| `#onSuccess(...)`         | Siempre.                                               |
| `#onInvalid(validations)` | Cuando el `switch (status)` tiene un `case "invalid"`. |

En un fragmento con detección de cambios (§9), `#onSuccess` renueva `#saved`.

Está prohibido llamar a `#openMessage()` desde el flujo de envío: el envío delega en la tríada, y la tríada decide qué
mensaje mostrar. Un `#submit()` que llama directamente a `#openMessage("error")` impide que otra rama de envío reutilice
la misma reacción.

```js
// correcto
case undefined:
case "error": this.#onError("error"); break;

// incorrecto
case "error": this.#openMessage("error"); break;
```

### 7.6. Estados delegados

Un `case` que delega por completo en otra clase y no toca el estado local (`"unauthorized"`, una aceptación de políticas
pendiente) se resuelve en línea dentro del `switch`, sin extraer un método `#on{State}()`.

```js
case "unauthorized": UIExamplePage.exit(); break;
case "policies": UIExamplePolicies.open(); break;
```

### 7.7. Despacho entre ramas de envío

Cuando un formulario tiene más de un flujo de envío, `#submit()` no llama a la API: despacha. Cada rama es un
`#submit{Flow}()` si va directo a la API, o un `#confirm{Action}()` si antes requiere una confirmación del usuario,
típicamente un código de verificación.

```js
static async #submit() {
	const { enabledSwitch } = this.#wuiComponents;
	if (enabledSwitch.activated) {
		await this.#submitEnable();
	} else {
		this.#enableSubmitButton(false);
		UIExampleVerify.open({ onAccept: code => this.#confirmDisable(code) });
	}
}
```

---

## 8. Nomenclatura de archivos

Patrón: `{namespace}-{ui}-{group}-{fragment}.[htm|css|js]`, en kebab-case, dentro de un directorio con el mismo nombre
sin el prefijo `{namespace}`. `{namespace}` es el prefijo que el proyecto define para sus archivos.

```
fragments/any-home-profile-general/{namespace}-any-home-profile-general.js
fragments/desk-home-subscription/{namespace}-desk-home-subscription.js
```

`{ui}` es `any` cuando el fragmento atiende a más de una interfaz de usuario. `{group}` es libre: una página (`access`,
`home`), `any` si atiende a varias, u otra agrupación (`error`, `content`). El nombre **no lleva sufijo de tipo**: la
jerarquía lo lleva. Un fragmento montado dentro de otro se nombra con el nombre de su padre más su propio segmento
(`any-home-profile` › `any-home-profile-menu`), y un fragmento con más de un padre no nombra a ninguno de ellos.

La naturaleza del elemento vive en el `id` de su entrada de composición (`profileGeneralForm`), que es idéntico al `id`
de la raíz del `.htm` y termina en `Section`, `Form`, `Fieldset`, `Modal`, `Page`, `Panel`, `View`, `Button` o
`Script`. Un `Section` acepta `<section>`, `<header>` o `<footer>` como raíz; los demás, la etiqueta del mismo nombre
(`Modal`, `Page`, `Panel` y `View` son `<div>`).

---

## 9. Detección de cambios

Un fragmento que edita un registro ya guardado habilita su botón de envío solo mientras los valores difieren de los
guardados. Enviar valores sin cambios manda una solicitud que no escribe nada nuevo, y el servidor puede igualmente
registrarla.

Aplica a un fragmento con botón de envío cuyos campos se cargan desde un registro guardado. Un fragmento que crea o
edita toma el formulario vacío como base cuando crea.

Un fragmento que ejecuta una acción sobre campos que parten vacíos (un cambio de contraseña) no tiene un registro
guardado con que comparar. Su botón parte deshabilitado y se habilita mientras algún campo editable no esté vacío, con
`#getValuesFilled()` en lugar de `#getValuesChanged()`: retorna `true` cuando algún campo no está vacío, se llama desde
el `input` de cada campo, y `reset()` deja el botón deshabilitado de nuevo.

No aplica a un formulario de acceso, porque el autocompletado del navegador puede llenar sus campos sin disparar `input`
y el botón quedaría deshabilitado, ni a un fragmento sin botón.

El fragmento declara, antes de `init()` (§3):

```js
static #saved = "";

static #getValues() {
	const { form } = this.#wuiComponents;
	return { name: form.getValue("name").trim() };
}

static #getValuesChanged() {
	return JSON.stringify(this.#getValues()) !== this.#saved;
}
```

- `#getValues()` retorna cada campo que el usuario puede editar, con el texto recortado, y nada más: ningún campo oculto
  ni campo que el usuario no pueda cambiar.
- `load()` asigna los campos, luego `#saved = JSON.stringify(this.#getValues())` y `#enableSubmitButton(false)`, en ese
  orden: un evento de cambio disparado al asignar un valor no debe dejar el botón habilitado.
- Cada campo editable llama a `this.#enableSubmitButton(this.#getValuesChanged())`: `input` en los campos de texto, el
  callback de cambio en el constructor de switches y selectpickers.
- `#onSuccess` renueva `#saved`, para que un formulario que sigue abierto no ofrezca guardar lo recién guardado.
- Tras un envío fallido el botón se habilita de nuevo: los valores siguen difiriendo de los guardados.

---

## Verificación

```bash
# §2 — nombres de método prohibidos
grep -rnE "static[[:space:]]+(async[[:space:]]+)?#?(enableButton|enableButtons|enableAllButtons|enable|prepare|setup|signin|signout)\(" {scope} --include="*.js"

# §4 — campos estáticos públicos
grep -rnE $'^\tstatic[[:space:]]+[A-Za-z_$][A-Za-z0-9_$]*[[:space:]]*(=|;)' {scope} --include="*.js"

# §8 — nombres de archivo fuera del patrón (el directorio del fragmento y el archivo comparten el nombre tras el namespace)
find {scope} -path "*/fragments/*" -name "*.js" | awk -F/ '{d=$(NF-1); f=$NF; sub(/\.js$/,"",f); if (substr(f, length(f)-length(d)+1) != d) print}'
```

## Revisión manual

- §2: nombres de método contra el diccionario.
- §3: orden de declaración por fase.
- §4: visibilidad efectiva de cada miembro contra sus llamadores reales, incluidos el markup y los archivos de idioma.
- §5: el límite entre `init()` y `load()`.
- §7.5: presencia de la tríada de reacción.
- §8: `id` de composición igual al `id` de la raíz del `.htm`, con un sufijo y una etiqueta raíz aceptados.
- §9: todo fragmento que edita un registro guardado detecta cambios; ninguno sin estado guardado lo hace.
