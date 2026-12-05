# CSS

Reglas generales para CSS. Aplican a todo archivo `.css` del alcance del proyecto. Una spec `css-{uso}` las extiende o
restringe para un tipo de archivo; la cabecera del archivo, la nomenclatura de las variables de biblioteca o de
aplicación y las capas donde se declaran las definen las specs de uso.

> Traducción de lectura. El texto normativo es `src/wui-js/specs/coding/css-0.2.md`.

## 1. Indentación

La indentación usa el carácter tabulador `\t`.

---

## 2. Saltos de línea

- El separador es **una sola línea en blanco, nunca dos o más seguidas**, en cualquier parte del archivo.
- Una línea en blanco después de la cabecera, cuando el archivo la tiene.
- Una línea en blanco entre reglas.
- Una línea en blanco al inicio de cada bloque `@` (`@supports`, `@media`, `@keyframes`, ...).
- Ninguna línea en blanco dentro de una regla, salvo la línea previa y la posterior a un comentario dentro de la regla.

```css
/* correcto */
.example-main {
	display: flex;
	position: absolute;
}

@media screen and (max-width: 767px) {

	.example-main {
		width: 100%;
	}
}

@keyframes example-spin {

	0% {
		transform: rotate(0deg);
	}

	100% {
		transform: rotate(360deg);
	}
}
```

---

## 3. Nomenclatura de reglas

Los nombres de clase, de keyframes y de propiedades personalizadas van en inglés y en kebab-case.

Excepción: una regla ligada directamente a un id del DOM (`#exampleForm`) conserva el id tal como está escrito; el id no
sigue la convención kebab-case del resto de las reglas.

---

## 4. Orden de las reglas

Las reglas siguen la estructura del HTML que estilizan: primero la regla del elemento raíz, luego sus hijos en el orden
en que aparecen en el HTML. Las reglas con el selector universal `*` van antes que las reglas explícitas que comparten
el mismo padre.

Los bloques `@supports` y `@media` van al final de las reglas que comparten su contexto, en el mismo orden que esas
reglas. Cuando hay más de un `@media`, van de la pantalla más pequeña a la más grande: `max-width` antes que
`min-width`.

Un selector múltiple pone cada selector en su propia línea, sin líneas en blanco entre ellos.

```css
/* correcto */
.example-banner,
.example-banner * {
	box-sizing: border-box;
}

.example-banner {
	display: flex;
	position: absolute;
}

.example-banner > .content {
	display: flex;
	flex-direction: column;
}

@media screen and (max-width: 767px) {

	.example-banner {
		display: none;
	}
}

@media screen and (min-width: 768px) {

	.example-banner {
		width: 50%;
	}
}
```

---

## 5. Orden de las declaraciones dentro de una regla

### 5.1. Variables locales

Las variables locales van primero: propiedades personalizadas que aplican solo dentro de la regla o sus descendientes, y
cuyo nombre no pertenece a un prefijo de biblioteca o de aplicación (esos los definen las specs de uso).

```css
/* correcto */
.example-button {
	--button-radius: calc(var(--example-button-height) / 2);
	display: flex;
}
```

### 5.2. Propiedades

Las propiedades van de la más externa a la más interna, en los grupos siguientes y, dentro de cada grupo, en el orden
indicado. Una propiedad que no está listada va junto a la propiedad listada de su familia.

#### 5.2.1. Generación de contenido

`content`, `quotes`, `counter-reset`, `counter-increment`.

#### 5.2.2. Posición del elemento

`position`, `z-index`, `top`, `left`, `right`, `bottom`, `float`, `clear`, `display`.

#### 5.2.3. Modelo de caja

Lados en el orden `top → left → right → bottom`:

`width`, `min-width`, `max-width`, `height`, `min-height`, `max-height`, `shape-outside`, `shape-margin`,
`aspect-ratio`, `box-sizing`, `box-shadow`, `margin`, `margin-top`, `margin-left`, `margin-right`, `margin-bottom`,
`outline`, `outline-width`, `outline-style`, `outline-offset`, `outline-color`, `border`, `border-top`, `border-left`,
`border-right`, `border-bottom`, `border-width`, `border-top-width`, `border-left-width`, `border-right-width`,
`border-bottom-width`, `border-style`, `border-top-style`, `border-left-style`, `border-right-style`,
`border-bottom-style`, `border-color`, `border-top-color`, `border-left-color`, `border-right-color`,
`border-bottom-color`, `border-radius`, `border-top-left-radius`, `border-top-right-radius`,
`border-bottom-left-radius`, `border-bottom-right-radius`, `border-collapse`, `border-spacing`, `background`,
`background-color`, `background-image`, `background-position`, `background-size`, `background-repeat`,
`background-attachment`, `background-origin`, `background-clip`, `backdrop-filter`, `padding`, `padding-top`,
`padding-left`, `padding-right`, `padding-bottom`, `object-fit`, `object-position`.

#### 5.2.4. Comportamiento del contenido

`color-scheme`, `cursor`, `pointer-events`, `accent-color`, `appearance`, `isolation`, `mix-blend-mode`,
`-webkit-touch-callout`, `user-select`, `touch-action`, `-webkit-tap-highlight-color`, `overflow`, `overflow-x`,
`overflow-y`, `overflow-anchor`, `overscroll-behavior`, `scrollbar-width`, `scrollbar-color`, `scroll-behavior`,
`scroll-snap-type`, `scroll-snap-align`, `resize`, `clip`, `clip-path`, `mask`, `mask-image`, `mask-position`,
`mask-repeat`, `visibility`, `opacity`, `filter`, `transition`, `transition-property`, `transition-duration`,
`transition-timing-function`, `transition-delay`, `animation`, `animation-name`, `animation-duration`,
`animation-timing-function`, `animation-delay`, `animation-iteration-count`, `animation-direction`,
`animation-fill-mode`, `animation-play-state`, `transform`, `transform-origin`, `transform-style`, `perspective`,
`will-change`, `caret-color`.

#### 5.2.5. Disposición del contenido

`flex`, `-webkit-box-orient`, `-webkit-box-pack`, `flex-direction`, `flex-wrap`, `flex-flow`, `flex-grow`,
`flex-shrink`, `flex-basis`, `align-content`, `align-items`, `align-self`, `justify-content`, `justify-items`,
`justify-self`, `place-content`, `place-items`, `place-self`, `gap`, `row-gap`, `column-gap`, `order`, `grid`,
`grid-column`, `grid-row`, `grid-area`, `grid-template-columns`, `grid-template-rows`, `grid-template-areas`,
`grid-template`, `grid-auto-columns`, `grid-auto-rows`, `grid-auto-flow`, `columns`, `column-count`, `column-rule`,
`column-span`, `column-width`, `list-style`, `list-style-type`, `list-style-position`, `list-style-image`,
`table-layout`, `vertical-align`, `caption-side`, `empty-cells`.

#### 5.2.6. Tipografía y texto

`line-height`, `line-clamp`, `letter-spacing`, `word-spacing`, `word-break`, `word-wrap`, `overflow-wrap`,
`white-space`, `writing-mode`, `direction`, `unicode-bidi`, `tab-size`, `text-align`, `text-align-last`, `text-justify`,
`text-indent`, `text-decoration`, `text-decoration-line`, `text-decoration-style`, `text-decoration-color`,
`text-decoration-thickness`, `text-underline-offset`, `text-transform`, `text-overflow`, `text-shadow`, `text-wrap`,
`font`, `font-family`, `font-size`, `font-size-adjust`, `font-weight`, `font-style`, `font-variant`, `font-stretch`,
`font-feature-settings`, `font-kerning`, `color`.

`line-clamp` siempre va con `-webkit-line-clamp` (§6).

---

## 6. Prefijos de proveedor

Un prefijo de proveedor (`-webkit-`, `-moz-`, `-o-`, `-ms-`) no se escribe cuando la propiedad estándar tiene soporte
suficiente; si se encuentra uno, se elimina.

Cuando una propiedad aún necesita su prefijo, la declaración con prefijo va inmediatamente antes que la estándar. Una
propiedad con prefijo sin equivalente estándar (`-webkit-tap-highlight-color`) ocupa su lugar en §5.2.

Las propiedades con prefijo sin equivalente estándar son `-webkit-tap-highlight-color`, `-webkit-touch-callout`, `-webkit-box-orient` y
`-webkit-box-pack`, y `-webkit-line-clamp` junto con `display: -webkit-box`. `-webkit-box-pack` alinea el contenido a lo largo del eje de un `-webkit-box`, algo que `justify-content` no hace en ese display, así que es la única forma de centrar verticalmente un texto limitado por líneas. Un pseudo-elemento con prefijo
(`::-webkit-scrollbar`, `::-moz-range-thumb`) es un selector, no una propiedad, y esta regla no se le aplica.

```css
/* correcto: el prefijo aún es necesario, antes de la propiedad estándar */
-webkit-line-clamp: 3;
line-clamp: 3;

/* incorrecto: linear-gradient tiene soporte estándar completo */
background-image: -webkit-linear-gradient(...);
background-image: -moz-linear-gradient(...);
background-image: linear-gradient(...);
```

---

## 7. Comentarios

Los comentarios siguen `specs-0.2.md` §8. La única forma es una sola línea que nombra una regla, una sección o un
conjunto de reglas relacionadas.

```css
/* correcto */
/* global */
/* light dark modes */
/* example-button default */

/* incorrecto: más de una línea */
/*
 * This rule controls the background of the panel
 * when it is disabled.
 */
```

Al normalizar un archivo, los comentarios de una línea con el formato se conservan, los comentarios de una línea fuera
del formato se eliminan y los comentarios de varias líneas se retiran del código.

---

## Verificación

```bash
# §1 — indentación con espacios
grep -rnE "^( {2}| {4})" {scope} --include="*.css"

# §2 — dos o más líneas en blanco consecutivas
find {scope} -name "*.css" | xargs awk 'FNR==1{b=0} /^[ \t]*$/{if(b){print FILENAME":"FNR}; b=1; next} {b=0}'

# §6 — propiedad con prefijo no seguida inmediatamente de su propiedad estándar, o valor con prefijo
find {scope} -name "*.css" | xargs awk 'FNR==1{if(w!="")print w; w=""} {if(w!=""){if($0 !~ "^[[:space:]]*" s "[[:space:]]*:")print w; w=""}} match($0,/^[[:space:]]*-(webkit|moz|o|ms)-[a-z-]+[[:space:]]*:/){d=substr($0,RSTART,RLENGTH); gsub(/[[:space:]:]/,"",d); if(d !~ /^-webkit-(tap-highlight-color|touch-callout|box-orient|box-pack|line-clamp)$/){s=d; sub(/^-[a-z]+-/,"",s); w=FILENAME":"FNR}; next} /:[^;{]*[[:space:](]-(webkit|moz|o|ms)-/ && !/display:[[:space:]]*-webkit-box/{print FILENAME":"FNR} END{if(w!="")print w}'

# §7 — comentarios de varias líneas
find {scope} -name "*.css" | xargs awk 'FNR==1{h=($0 ~ /^\/\*/)} h{if($0 ~ /\*\//)h=0; next} /\/\*/ && !/\*\//{print FILENAME":"FNR}'
```

## Revisión manual

- §3: nombres en inglés y en kebab-case.
- §4: orden de las reglas respecto de la estructura del HTML, y orden de los `@media`.
- §5: orden de las declaraciones dentro de cada regla.
- §6: si cada propiedad con prefijo que precede a su estándar sigue siendo necesaria para los navegadores soportados;
  si no, se elimina.
- §7: cada comentario de una línea nombra lo que encabeza.
