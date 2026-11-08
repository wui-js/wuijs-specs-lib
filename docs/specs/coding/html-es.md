# HTML

Reglas generales para archivos HTML: documentos completos (`.html`) y fragmentos que se insertan en un documento
(`.htm`).

> Traducción de lectura. El texto normativo es `src/wui-js/specs/coding/html-0.1.md`.

## 1. Indentación

La indentación usa un tabulador `\t` por nivel de anidamiento. Todo elemento se indenta un nivel más que su padre,
incluidos `<head>` y `<body>` dentro de `<html>`.

```html
<!-- correcto -->
<html>
	<head>
		<title></title>
	</head>
	<body>
		<section id="mainSection"></section>
	</body>
</html>
```

---

## 2. Saltos de línea

- Un elemento por línea. Un elemento cuyo único contenido es texto o nada queda en una línea (`<div
  class="output"></div>`, `<title>Home</title>`).
- Sin líneas en blanco entre elementos, incluidos el inicio y el final de `<head>` y `<body>`.
- Nunca dos líneas en blanco consecutivas.

---

## 3. Estructura del documento

Un documento completo comienza con `<!DOCTYPE html>` y tiene `<html>`, `<head>` y `<body>`.

Dentro de `<head>`, en este orden:
1. `<title>`.
2. `<meta>`: `charset` primero, luego `viewport` y el resto.
3. `<link>`: primero los íconos, luego las hojas de estilo en orden de carga (las librerías antes que las hojas propias
   del documento).
4. `<script>` externos en orden de carga (las librerías antes que los scripts propios del documento).

Dentro de `<body>`, primero van los contenedores, luego los elementos `<script>` externos y, al final, un `<script>`
inline cuando el documento lo necesita para iniciar su código.

Un fragmento (`.htm`) no tiene `<!DOCTYPE>`, `<html>`, `<head>` ni `<body>`: su raíz es el elemento que provee, en el
nivel de indentación cero.

---

## 4. Elementos y atributos

- Nombres de elementos y atributos en minúscula.
- Valores de atributos entre comillas dobles.
- Elementos void sin barra de cierre: `<meta charset="utf-8">`, `<input type="text">`, nunca `<br/>`.
- Atributos booleanos sin valor: `novalidate`, `disabled`.
- Atributos de `<link>` en el orden `type`, `rel`, `href`; `<script>` externo en el orden `type`, `src`, con
  `type="text/javascript"`. Un `<script>` inline no tiene atributos.

```html
<!-- correcto -->
<link type="text/css" rel="stylesheet" href="/styles/app.css">
<script type="text/javascript" src="/scripts/app.js"></script>

<!-- incorrecto -->
<link rel="stylesheet" href='/styles/app.css' />
<script src="/scripts/app.js" type="text/javascript"></script>
```

---

## 5. Nomenclatura

- `id` en camelCase y en inglés, terminado con el rol del elemento: `Section`, `Form`, `Fieldset`, `Modal`, `Page`,
  `Panel`, `View` (`loadSection`, `profilePermissionsForm`, `messageModal`).
- `name` en camelCase y en inglés (`name="profilePermissions"`).
- `class` en kebab-case y en inglés (`class="wui-list permissions"`, `class="output number-formatting"`).

---

## 6. Separación de responsabilidades

- Sin atributos `style`: los estilos viven en hojas de estilo.
- Sin atributos de evento inline (`onclick`, `onload`, ...): los listeners se registran desde JavaScript. Los atributos
  que una librería genera en tiempo de ejecución a partir de su propia configuración quedan fuera de esta regla.
- Sin comentarios HTML. Un contenedor se identifica por su `id` y `class`, no por un comentario.

---

## Verificación

La salida vacía significa sin violaciones.

```bash
# §1 — indentación con espacios
grep -rnE "^( {2}| {4})<" {scope} --include="*.html" --include="*.htm"

# §1 — <head> o <body> sin indentar dentro de <html>
grep -rnE "^</?(head|body)[ >]" {scope} --include="*.html"

# §2 — línea en blanco justo después de <head> o <body>, o justo antes de su etiqueta de cierre
find {scope} -name "*.html" -exec awk 'p ~ /<(head|body)[ >]/ && /^[ \t]*$/ || /<\/(head|body)>/ && p ~ /^[ \t]*$/ {print FILENAME":"FNR} {p=$0}' {} +

# §4 — etiquetas en mayúscula, comillas simples, elementos void con cierre automático
grep -rnE "<[A-Z]+[ >]|<[a-z]+ [^>]*=[ ]*'[^']*'|<(meta|link|input|br|img|hr)[^>]*/>" {scope} --include="*.html" --include="*.htm"

# §4 — orden de atributos en <link> y <script> externo
grep -rnE "<link (rel|href)=|<script (src)=" {scope} --include="*.html" --include="*.htm"

# §5 — ids en kebab-case o snake_case, clases en camelCase
grep -rnE " id=\"[a-z]+[-_]|class=\"[^\"]*[a-z][A-Z]" {scope} --include="*.html" --include="*.htm"

# §6 — atributos style, atributos de evento inline, comentarios
grep -rnE " style=\"| on[a-z]+=\"|<!--" {scope} --include="*.html" --include="*.htm"
```

## Revisión manual

- §2: un elemento por línea; los elementos con texto o sin contenido quedan en una línea.
- §3: orden de los hijos de `<head>` y de los scripts de `<body>`.
- §5: cada `id` termina con el rol de su elemento.
