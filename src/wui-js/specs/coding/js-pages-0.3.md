# JS pages

Rules for page classes: the `.js` file of each HTML page that composes fragments with `WUIBody`. They extend and
restrict `js-0.2`; they do not repeat it. They share with `js-fragments-0.3` the names `#htmlElements`,
`#wuiComponents`, `init()`, the `on{Event}` prefix and the absence of public fields, but not its dictionary or its
order: a page does not submit forms or open modals, it orchestrates.

## 1. Role

There is **a single page class per HTML document**, and it is the orchestrator: it resolves the session state, composes
the fragments, applies the language and exposes that state to the other classes. It is a static class named
`UI{Namespace}Page`, and the name is the same in every page of the project: only one is loaded per document, as with
homonymous fragments (`js-fragments-0.3` §1).

Each page exposes only what its own fragments need. A page with a session exposes `exit()`; an access page without a
session does not.

---

## 2. State: `#properties` and its accessors

All the state of the page lives in a single private field `#properties`, declared with its keys and initial values in
view. There are no loose state fields.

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

Each key has a `static get` that returns it. A `static set` is declared only when another class must be able to write
that key; every other write happens inside the page, on `#properties`.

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

`getProperties(...names)` is the access point that fragments use to read several keys at once. It delegates to the
getters, so a key without a getter is not reachable from outside:

```js
static getProperties(...names) {
	const result = {};
	names.forEach(name => { result[name] = this[name]; });
	return result;
}
```

From a fragment:

```js
// correct
const { hostEnv, lang, langdata } = UIExamplePage.getProperties("hostEnv", "lang", "langdata");

// correct: a single key, through its getter
const totpEnabled = UIExamplePage.totpEnabled;

// incorrect: direct access to a private field of another class
const lang = UIExamplePage.#properties.lang;
```

---

## 3. Lifecycle

`init()` takes no arguments and runs this sequence:

1. `#load()`: fills `#properties` by reading the environment, local storage and URL parameters. It is an action the
   class orders, not a reaction: it has no `on` prefix.
2. Takes the page's composition data (headers and fragments) from its layout (§6) and sets the `<head>` and the theme.
3. Composes the fragments with `WUIBody`, created with `onCompleted` pointing to `#onReady()`. Each fragment entry
   declares its `id` explicitly, equal to the `id` of the root of its `.htm`; nothing derives it from the path.
4. `#onReady()`: reacts to the end of the composition: applies the language with `setLang()` and fades out the loading
   screen.

The `#load()` of a page is **not** the `load()` of a fragment. The fragment fills its elements with values that change
per session and may expose it; the page fills its own internal state, once, and it is always private.

---

## 4. Declaration order

```
static #{path, language set and timestamp constants}
static #properties
static #htmlElements
static #wuiComponents

get {property}()                        ← one getter per key of #properties, in the order of #properties
set {property}(value)                   ← right after its getter
getProperties(...names)

get{Thing}()                            ← readers of storage, of the API and of the URL
set{Thing}()                            ← writers of storage, of the theme and of the language

init()
#load()
#onReady()

{page actions}                          ← navigation, download, confirmations, exit
```

The page actions close the file and are ordered from the entry point to its branches, like the submission block of a
fragment.

---

## 5. Verb dictionary

Pages use the dictionary of `js-fragments-0.3` §2 for everything they share (`init`, `get{Thing}`, `set{Thing}`,
`open{Thing}`, `download{Thing}`, `confirm{Action}`, `on{Event}`) and add these, which exist only at this level:

| Canonical name            | Meaning                                                            |
| ------------------------- | ------------------------------------------------------------------ |
| `getProperties(...names)` | Single point of multiple reading of the state, for the fragments.  |
| `setData(storage, data)`  | Persists data in local storage.                                    |
| `setLang(lang, onLoad)`   | Loads a language set and merges it into `langdata`.                |
| `setThemeColor(mode)`     | Sets the theme color of the document.                              |
| `is{State}(...)`          | Boolean query of the state, for a declarative `enabled` reference. |
| `#load()`                 | Fills `#properties`. Always private.                               |
| `#onReady()`              | Reacts to the end of the fragment composition.                     |
| `exit()`                  | Closes the session and leaves the page.                            |

---

## 6. File naming

Pattern: `[{namespace}-]{group}.[html|js|json]`, inside `pages/{ui}/{group}/`. The directory already names the ui, so
the file does not repeat it. `{namespace}`, when the project defines one, is the prefix of its files. The `.json`, when
the project uses it, declares the page's headers and fragments, so the `.html` does not carry them inline; the page
reads it when it starts. It is data (`json-0.1`): it holds no functions. A condition of an entry that a JSON value
cannot express is resolved by the page class, in one private method that decides by the `id` of the fragment.

```
pages/desk/access/access.html / .js / .json
pages/desk/home/home.html / .js / .json
```

A `[{namespace}-]{group}.css` in the same directory is accepted only when the design needs styles shared by several
fragments exclusive to that page. Otherwise, styles go in the fragment or in the project's global styles.

---

## Verification

```bash
# §2 — public static fields in page classes
grep -rnE $'^\tstatic[[:space:]]+[A-Za-z_$][A-Za-z0-9_$]*[[:space:]]*(=|;)' {scope} --include="*.js"

# §3 — #load or #onReady with the wrong prefix
grep -rnE "static[[:space:]]+(async[[:space:]]+)?#(onLoad|ready)\(" {scope} --include="*.js"
```

## Manual review

- §1: a single page class per document, exposing only what its fragments need.
- §2: each key of `#properties` has its getter; setters only for keys written from outside.
- §3: `#load()` is an action and `#onReady()` a reaction.
- §4: declaration order by phase.
- §6: the `.json` holds only data, and every condition it cannot express lives in the page's private method, keyed by
  the fragment's `id`.
