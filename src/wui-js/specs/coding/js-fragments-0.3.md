# JS fragments

Rules for fragment classes: the `.js` file of each fragment, the trio `.htm`/`.css`/`.js` that a page composes with
`WUIBody`. They extend and restrict `js-0.2`; they do not repeat it. Page classes follow `js-pages-0.3`.

A fragment class is a static class: it is never instantiated, and all its fields and methods are `static`.

## 1. Homogeneity

One action, one name. Two methods that do the same thing, or almost the same thing, in different classes have the same
name.

**Visibility is not part of the name.** `open()` and `#open()` are the same name for this rule: the root is fixed by §2
(dictionary), and the `#` is decided afterwards, separately, by §4 (visibility). A method does not change its name when
it changes its visibility, nor gets a different name for being private.

**Homonymous classes do not share a contract.** Two classes with the same name in different user interfaces (for example
`admin`, `desk`, `public`, `mobile`) serve different requirements, and only one of them is loaded per page. They are not
required to expose the same public methods. Homogeneity is checked inside each class and against the dictionary, never
between homonyms.

---

## 2. Canonical verb dictionary

| Phase       | Canonical name             | Meaning                                                            |
| ----------- | -------------------------- | ------------------------------------------------------------------ |
| Lifecycle   | `init()`                   | Initializes the components and sets what is invariant per session. |
|             | `init{Component}()`        | Re-initializes a component after an external composition.          |
|             | `load()`                   | Fills the values that may change per session.                      |
| Query       | `get{Thing}()`             | Returns a value or a component. No side effects.                   |
|             | `getValues()`              | Returns the current values of the fields the user can edit.        |
|             | `getValuesChanged()`       | Returns whether those values differ from the saved ones.           |
|             | `getValuesFilled()`        | Returns whether any editable field is not empty.                   |
| Composition | `addHtml(html, options)`   | Injects markup from another fragment into the host fragment.       |
|             | `set{Thing}(value)`        | Sets a value in a control, with no further consequence.            |
| Opening     | `open()` / `close()`       | Opens and closes the fragment's own modal.                         |
|             | `open{Thing}()`            | Opens a modal of another fragment (`openMessage`, `openVerify`).   |
|             | `close{Thing}()`           | Closes a subordinate element (`closePickers`).                     |
| Navigation  | `goPage()` / `goBack()`    | Changes page and goes back.                                        |
|             | `goTab()`                  | Changes tab.                                                       |
| Selection   | `select{Thing}(...)`       | Reacts to a user choice and runs its consequence.                  |
| Validation  | `validate(values)`         | Validates locally and returns the failed validation keys.          |
|             | `validate{Thing}()`        | Partial validation of a specific field or group.                   |
| Buttons     | `enableSubmitButton(bool)` | Enables the submit button.                                         |
|             | `enableAcceptButton(bool)` | Enables the accept button of a modal.                              |
|             | `enableControls(bool)`     | Enables two or more interactive controls of any kind.              |
|             | `lockSubmitButton(bool)`   | Toggles the loading icon of the submit button.                     |
|             | `lockAcceptButton(bool)`   | Same for the accept button.                                        |
| Submission  | `verify{Thing}()`          | Submission that requests or checks a verification (`verifyEmail`). |
|             | `submit()`                 | Submission to the API, or dispatch among the submission branches.  |
|             | `submit{Flow}()`           | A specific submission branch when `submit()` dispatches.           |
|             | `confirm{Action}(code)`    | Submission branch that requires a previous user confirmation.      |
|             | `download{Thing}()`        | Downloads a generated or remote file.                              |
| Reaction    | `on{Event}(...)`           | Reacts to a result that already happened.                          |
| Cleanup     | `reset()`                  | Returns the fragment to its initial state.                         |

Names forbidden because they duplicate a canonical one: `enableButton`, `enableButtons`, `enableAllButtons`, `enable`,
`prepare`, `setup`, `signin`, `signout`.

---

## 3. Declaration order

In two spans, **not by visibility**: first what the class offers to be used (data, accessors, formatters, the reading
`get*` methods, the construction of its structure and the writing `set*` methods), then its lifecycle from `init()`, in
order of execution. It is the same criterion as `js-components` §7. Phases that do not apply are omitted; the relative
order of those that do is never changed.

```
static #{path and key constants}
static #{state fields}
static #htmlElements
static #wuiComponents

get {field}()                             ← accessors: first block of functions
set {field}()

#{value}Icon()                            ← pure formatters used by the components
#{value}Cell()
#{value}Text()
#{value}Label()

get*()                                    ← every get, public and private, in a single block
is*()                                     ← reading predicates
#read{Thing}()                            ← reads the value of an element

addHtml()
#build{Thing}()                           ← creates elements, even when open() or init() calls it
#print{Thing}()                           ← writes data into the view
#fill{Thing}()
#store{Thing}()                           ← writes the data of the view into the state
set{Thing}()

init()                                    ← start of the lifecycle
init{Component}()
load()
#load{Thing}()
refresh()                                 ← reload requested from outside

open()
close()
close{Thing}()
go*()
select*()
add*()                                    ← public operations that other units invoke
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
#remove{Thing}()                          ← actions confirmed by the user
#save{Thing}()
#leave()
#apply{Thing}()
#download{Thing}()

#onError()
#onInvalid()
#onSuccess()
#on{Other}()

reset()
focus()                                   ← called by the parent after reset() when the fragment is shown
```

**An accessor is placed by its form, not by its name.** Every `get`/`set` accessor goes in the first block of functions,
even when its name does not start with `get`/`set`: `static get loadStart()` is an accessor, not an action of the `get*`
phase, which groups methods like `getComponent()`.

**`remove*` and `save*` are placed by visibility.** A public one is an operation that other units invoke and goes with
`open()` (§4); a private one is a branch of the submission flow and goes with `#submit()`.

**Every method has a place.** A name that matches no phase of this list is a finding: it is renamed to the family that
describes what it does.

Inside the submission block the order goes from the entry point to its branches. When the button triggers `#submit()`
and it dispatches, `#submit()` goes first; when the button triggers `#confirm{Action}()` and that method ends up calling
`#submit()`, `#confirm{Action}()` goes first.

State fields (flags that keep the step of a callback, the version of a document in progress) are declared before
`#htmlElements`, grouped without blank lines between them. `#saved` (§9) is one of them.

From `init()` on, reading from top to bottom follows the order of execution: what happens when the fragment is imported,
then when it is opened, then when it is submitted, and at the end what reacts to the result. `reset()` closes the file
because it takes the class back to its starting point. The `get*` methods form a single block, without separating public
from private, as a direct application of §1: `#getValues()` and `#getValuesChanged()` (§9) belong to it.

---

## 4. Visibility

No field is public. The state of a fragment is always read and written through a method.

A method is public **if and only if** it is called from outside its own file. Besides another `.js` file, these count as
an external call:

- the markup of a page or of a fragment (`.html`, `.htm`);
- a declarative reference to the method in the page's composition data (a `done`, `enabled` or `onClick` that names a
  class and a method);
- a language file, when the translated text includes an `href="javascript:..."`;
- a class of another module that is declared as a consumer, even if it does not exist yet: the method is documented as a
  declared API and is not made private for lack of callers.

Everything else is private (`#`). A private method without callers is dead code and is removed.

---

## 5. `init()` and `load()`

`init()` initializes the class's WUI components and sets what is invariant during the session or needs an initial setup:
hidden fields, DOM listeners, component callbacks. A component's style options go in its constructor, never by assigning
`className` afterwards.

`load()` fills the elements (forms, switches, lists) with the values that may change between sessions or between
openings: user data, contracted plan, accepted policies.

When the initial load is needed at start, `init()` calls `load()`. The visibility of `load()` is decided by §4, not by
this rule: public if the parent fragment also calls it, private if only `init()` does.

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

A fragment with change detection (§9) ends `load()` by fixing `#saved` and disabling the submit button.

---

## 6. Composition between fragments

A **host** fragment (an access form, a signup form) receives fieldsets from other fragments. The composition contract is
fixed:

| Method                     | Implemented by | Called by                                |
| -------------------------- | -------------- | ---------------------------------------- |
| `getForm()`                | the host       | the fieldset, to reuse the `WUIForm`     |
| `addHtml(html, options)`   | the host       | the fieldset, to inject its markup       |
| `initForm()`               | the host       | the fieldset, after injecting its markup |
| `enableSubmitButton(bool)` | the host       | the fieldset, when its validity changes  |

These four are the only accepted way for a class to expose a WUI component and its DOM to another class: the fieldset is
part of the same form, not an external observer.

A callback that the host fragment must receive is installed through a method, never through a public field:

```js
// correct
static #onSelect = null;

static setOnSelect(callback) {
	this.#onSelect = callback;
}

// incorrect: public field
static onSelect = null;
```

---

## 7. Form with validation

Fragments that submit a form to an API implement the methods of §2 in the order of §3.

### 7.1. `#validate(values)`

Receives the form values and returns an array of strings with the failed validation keys. Same rules as the backend.

```js
static #validate(values) {
	const validations = [];
	if (values.email === "") validations.push("emailEmpty");
	else if (!values.email.wuiValidateEmail()) validations.push("emailFormat");
	return validations;
}
```

### 7.2. `#openMessage(type, validations)`

Centralizes the messages shown to the user through the project's message fragment. Standard types: `"invalid"`,
`"error"`, `"responseError"`, `"success"`.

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

### 7.3. `#enableSubmitButton(enabled)` and `#lockSubmitButton(locked)`

`#enableSubmitButton` controls interactivity; `#lockSubmitButton` toggles the loading icon while the request is in
progress. They are independent. The parameter has no default value: every call site passes the argument explicitly, so a
default would be dead code.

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

When two or more controls are enabled together (provider buttons, an avatar picker next to the submit button), the
method is `#enableControls(enabled)` and it operates on all of them.

### 7.4. `#submit()`

An `async` method. Standard sequence:

1. Get the context properties and the form values.
2. Run the local validation.
3. Clear the form state (`clearInputs`, `closeKeyboard`).
4. Disable the button (`#enableSubmitButton(false)`) and turn on its loading icon (`#lockSubmitButton(true)`).
5. If there are local validations: delegate to `#onInvalid` and stop.
6. `try`: send to the API and process the response with `switch (status)`, delegating to the triad of §7.5.
7. `catch {}`: delegate to `#onError("responseError")`.
8. At the end, outside the `if`/`try`: `#lockSubmitButton(false)`.

`case undefined` is required and shares its body with `case "error"`. It covers a response without `status` (an
unexpected server failure, malformed JSON): without it the `switch` matches no `case` and the flow hangs, with the
button locked and no message to the user.

`#lockSubmitButton(false)` is always wrapped in `setTimeout(..., 100)`. `#lockSubmitButton(true)` starts
`icon.wuiFadein()`; if the response arrives, or fails, before that animation ends, an immediate `wuiFadeout()` overlaps
the running fade-in and the icon flickers. The 100 ms delay lets the fade-in finish.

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

### 7.5. Required reaction triad

Every class with a `submit*()` implements:

| Method                    | Required                                           |
| ------------------------- | -------------------------------------------------- |
| `#onError(type)`          | Always.                                            |
| `#onSuccess(...)`         | Always.                                            |
| `#onInvalid(validations)` | When the `switch (status)` has a `case "invalid"`. |

In a fragment with change detection (§9), `#onSuccess` renews `#saved`.

Calling `#openMessage()` from the submission flow is forbidden: the submission delegates to the triad, and the triad
decides which message to show. A `#submit()` that calls `#openMessage("error")` directly prevents another submission
branch from reusing the same reaction.

```js
// correct
case undefined:
case "error": this.#onError("error"); break;

// incorrect
case "error": this.#openMessage("error"); break;
```

### 7.6. Delegated states

A `case` that delegates entirely to another class and does not touch local state (`"unauthorized"`, a pending policy
acceptance) is resolved inline inside the `switch`, without extracting an `#on{State}()` method.

```js
case "unauthorized": UIExamplePage.exit(); break;
case "policies": UIExamplePolicies.open(); break;
```

### 7.7. Dispatch among submission branches

When a form has more than one submission flow, `#submit()` does not call the API: it dispatches. Each branch is a
`#submit{Flow}()` if it goes directly to the API, or a `#confirm{Action}()` if it first requires a user confirmation,
typically a verification code.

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

## 8. File naming

Pattern: `{namespace}-{ui}-{group}-{fragment}.[htm|css|js]`, in kebab-case, inside a directory with the same name
without the `{namespace}` prefix. `{namespace}` is the prefix the project defines for its files.

```
fragments/any-home-profile-general/{namespace}-any-home-profile-general.js
fragments/desk-home-subscription/{namespace}-desk-home-subscription.js
```

`{ui}` is `any` when the fragment serves more than one user interface. `{group}` is free: a page (`access`, `home`),
`any` if it serves several, or another grouping (`error`, `content`). The name **has no type suffix**: the hierarchy
carries it. A fragment mounted inside another is named with its parent's name plus its own segment (`any-home-profile` ›
`any-home-profile-menu`), and a fragment with more than one parent names none of them.

The nature of the element lives in the `id` of its composition entry (`profileGeneralForm`), which is identical to the
`id` of the root of the `.htm` and ends in `Section`, `Form`, `Fieldset`, `Modal`, `Page`, `Panel`, `View`, `Button`
or `Script`. A `Section` accepts `<section>`, `<header>` or `<footer>` as its root; the rest, the tag of the same name
(`Modal`, `Page`, `Panel` and `View` are `<div>`).

---

## 9. Change detection

A fragment that edits a record already saved enables its submit button only while the values differ from the saved ones.
Submitting unchanged values sends a request that writes nothing new, and the server may still record it.

It applies to a fragment with a submit button whose fields are loaded from a saved record. A fragment that creates or
edits takes the empty form as its baseline when it creates.

A fragment that runs an action on fields that start empty (a password change) has no saved record to compare with. Its
button starts disabled and is enabled while any editable field is not empty, with `#getValuesFilled()` in place of
`#getValuesChanged()`: it returns `true` when some field is not empty, is called from the `input` of each field, and
`reset()` leaves the button disabled again.

It does not apply to an access form, because browser autofill can fill its fields without firing `input` and the button
would stay disabled, nor to a fragment with no button.

The fragment declares, before `init()` (§3):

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

- `#getValues()` returns every field the user can edit, text trimmed, and nothing else: no hidden fields and no fields
  the user cannot change.
- `load()` sets the fields, then `#saved = JSON.stringify(this.#getValues())` and `#enableSubmitButton(false)`, in that
  order: a change event fired by setting a value must not leave the button enabled.
- Every editable field calls `this.#enableSubmitButton(this.#getValuesChanged())`: `input` on text fields, the change
  callback in the constructor of switches and selectpickers.
- `#onSuccess` renews `#saved`, so a form that stays open does not offer to save again what was just saved.
- After a failed submission the button is enabled again: the values still differ from the saved ones.

---

## Verification

```bash
# §2 — forbidden method names
grep -rnE "static[[:space:]]+(async[[:space:]]+)?#?(enableButton|enableButtons|enableAllButtons|enable|prepare|setup|signin|signout)\(" {scope} --include="*.js"

# §4 — public static fields
grep -rnE $'^\tstatic[[:space:]]+[A-Za-z_$][A-Za-z0-9_$]*[[:space:]]*(=|;)' {scope} --include="*.js"

# §8 — file names out of the pattern (fragment directory and file share the name after the namespace)
find {scope} -path "*/fragments/*" -name "*.js" | awk -F/ '{d=$(NF-1); f=$NF; sub(/\.js$/,"",f); if (substr(f, length(f)-length(d)+1) != d) print}'
```

## Manual review

- §2: method names against the dictionary.
- §3: declaration order by phase.
- §4: effective visibility of each member against its real callers, markup and language files included.
- §5: the boundary between `init()` and `load()`.
- §7.5: presence of the reaction triad.
- §8: composition `id` equal to the `.htm` root `id`, with an accepted suffix and root tag.
- §9: every fragment that edits a saved record detects changes; no fragment without saved state does.
