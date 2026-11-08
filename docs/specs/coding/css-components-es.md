# CSS — Componentes

Reglas para las hojas de estilo de las clases de componente de una librería WUIJS: `{prefix}-{component}-{version}.css`,
`{prefix}-{component}-{version}.root.css` y las hojas complementarias de un componente. Extienden `css-0.1.md` y nunca
lo repiten.

> Traducción de lectura. El texto normativo es `src/wui-js/specs/coding/css-components-0.1.md`.

## 1. Encabezado

Toda hoja de estilo de componente comienza con un encabezado CSSDoc, sin asteriscos al inicio de cada línea:

```css
/*
@file {prefix}-{component}-{version}.css
@class {Prefix}{Component}
@version {version}
@author {author} ({email})
@copyright {author} ({email})
*/
```

- `@file` es el nombre exacto del archivo, `@class` la clase a la que pertenece la hoja y `@version` la versión del
  nombre del archivo.
- Un encabezado en cualquier otro formato (asteriscos JSDoc, etiquetas faltantes) se reemplaza por este.

---

## 2. Archivos de un componente

| Archivo                                     | Contenido                                                                                                                                                   |
| ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `{prefix}-{component}-{version}.css`        | Las reglas del componente.                                                                                                                                  |
| `{prefix}-{component}-{version}.root.css`   | Solo un bloque `:root { }` que declara las variables de librería del componente (§5) con sus valores por defecto.                                           |
| `{prefix}-{component}-{version}.{name}.css` | Hoja complementaria opcional que se carga junto con la hoja base (ej: `.styles.css` con estilos de color alternativos, `.texts.css` con textos traducidos). |

- Los tres tipos comparten la versión del componente.
- Un componente sin estilos no tiene hojas.

---

## 3. Selectores anclados al componente

Todo selector de una hoja de componente incluye la clase raíz del componente, `.{prefix}-{component}`, en el compuesto
que selecciona la raíz (`.wui-button`, `button.wui-button`, `div[data-value="low"].wui-intensity`). El selector solo
puede estar precedido por un contexto sobre `html` o `body` (`body.dark pre.wui-codebox`). Un componente nunca da estilo
a elementos fuera de su raíz.

```css
/* correcto */
.wui-markdown iframe {
	max-width: 100%;
}

pre.wui-codebox[data-style="github"] {
	color-scheme: light;
}

/* incorrecto */
iframe {
	max-width: 100%;
}
```

---

## 4. Orden de las reglas

La estructura que sigue `css-0.1.md` §4 es la estructura HTML del componente: el elemento raíz y luego sus hijos en el
orden en que la clase los construye (el orden de sus `#htmlElements`).

La hoja `.root.css` queda exenta del orden de reglas, ya que contiene un único bloque `:root`.

---

## 5. Variables de librería

Los valores que un proyecto puede personalizar son variables de librería, declaradas en el `.root.css` del componente:

```
--{prefix}-{component}[-mobile][-{element}]-{property}[-{state}]
```

- `{prefix}` y `{component}` son los del nombre del archivo (`--wui-button-*`, `--wuiview-datalist-*`).
- `-mobile` marca la variante para pantallas angostas y va justo después del componente
  (`--wui-modal-mobile-back-textsize`). Aplica dentro de `@media screen and (max-width: 767px)`.
- `{element}` nombra el elemento hijo o la variante, de exterior a interior, una palabra en minúscula por nivel
  (`box-option`, `button-submit`). Se omite cuando la variable pertenece a la raíz.
- `{property}` es la propiedad CSS en una palabra en minúscula sin guiones (`bordercolor`, `borderradius`, `minwidth`,
  `horizontalpadding`), con estos nombres establecidos:

| `{property}`                           | Propiedad CSS                                |
| -------------------------------------- | -------------------------------------------- |
| `bgcolor`                              | `background-color`                           |
| `textcolor`                            | `color` del texto                            |
| `textsize`                             | `font-size`                                  |
| `textfont`                             | `font-family`                                |
| `textweight`                           | `font-weight`                                |
| `iconcolor`, `iconsize`, `iconopacity` | color, tamaño y opacidad de un ícono         |
| `src`                                  | el origen de una imagen o ícono (`url(...)`) |

- `{state}` es el estado de interacción, cuando el valor cambia con él: `out` (reposo), `over` (hover o foco), `focus`,
  `selected`, `activated`, `disabled`, `invalid`, `empty`, `notempty`.

```css
:root {
	--wui-button-default-height: 34px;
	--wui-button-default-bordercolor-out: #d5dce3;
	--wui-button-default-bordercolor-over: #b8c2cc;
	--wui-modal-mobile-back-textsize: 17px;
}
```

- Toda variable de librería usada en las hojas del componente se declara en su `.root.css`, también cuando la clase
  establece su valor en tiempo de ejecución.
- Toda variable declarada en `.root.css` es usada por las hojas del componente o por la clase.
- Un componente nunca redefine sus propias variables de librería dentro de sus reglas; un tema o un proyecto las
  sobrescribe en sus propias hojas.
- Un componente que contiene a otro puede redefinir las variables de librería del contenido, acotadas a su propio
  selector (un formulario que adapta los selectores que contiene).

---

## 6. Variables locales

Una variable local es una propiedad personalizada cuyo nombre no tiene prefijo de librería (`--button-radius`). Se
declara dentro de una regla como primera declaración (`css-0.1.md` §5.1) y sirve solo a esa regla y a sus descendientes.

- Su nombre va en kebab-case y comienza con una palabra del componente (`--button-radius`, `--box-filter`).
- Un valor que un proyecto debería poder personalizar es una variable de librería (§5), no una local.

```css
/* correcto */
button.wui-button {
	--button-radius: calc(var(--wui-button-default-height) / 2);
	border-radius: var(--button-radius);
}

/* incorrecto — una variable local con prefijo de librería */
button.wui-button {
	--wui-button-radius: calc(var(--wui-button-default-height) / 2);
}
```

---

## Verificación

La salida vacía significa sin violaciones, salvo donde un comentario indique que la salida es una lista para revisión.

```bash
# §1 — hojas sin encabezado en formato CSSDoc (sin asteriscos)
grep -rL "^@file " {scope} --include="*.css"

# §2 — .root.css con contenido fuera de :root (revisión: solo el encabezado y un bloque :root)
grep -rLz ":root {" {scope} --include="*.root.css"

# §3 — selectores de nivel superior sin clase raíz de componente
grep -rnE "^[^[:space:]@/*}:][^{]*[{,]$" {scope} --include="*.css" | grep -vE "\.[a-z]+-[a-z]+|:[0-9]+::?root"

# §5 — variables mobile con el sufijo -mobile al final en vez de después del componente
grep -rnoE -e "--[a-z]+-[a-z0-9-]+-mobile:" {scope} --include="*.root.css"

# §5, §6 — variables de librería declaradas dentro de reglas (revisión: válido solo para las variables de un componente contenido)
grep -rnE "^\t--[a-z]+-[a-z]+-[a-z0-9-]+:" {scope} --include="*.css" | grep -v "\.root\.css:"
```

## Revisión manual

- §1: las etiquetas del encabezado coinciden con el nombre del archivo y la clase.
- §4: las reglas siguen la estructura HTML que construye la clase.
- §5: cada nombre de variable sigue el patrón; toda variable usada está declarada en `.root.css`, y toda declarada es
  usada.
- §5: un componente no redefine sus propias variables de librería en sus reglas.
- §6: los valores pensados para personalizarse no son variables locales.
