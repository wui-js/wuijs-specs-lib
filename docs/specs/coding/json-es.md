# JSON

Reglas generales para archivos JSON escritos a mano: configuraciones, registros, traducciones (i18n) y fuentes de datos.
Los archivos cuyo formato define una herramienta de terceros (manifiestos de paquetes, configuraciones de editor o de
sandbox, catálogos de recursos) siguen estas reglas solo donde esa herramienta no los reescribe.

> Traducción de lectura. El texto normativo es `src/wui-js/specs/coding/json-0.1.md`.

## 1. Indentación

La indentación usa un tabulador `\t` por nivel de anidamiento.

---

## 2. Saltos de línea y espaciado

- Cada clave de un objeto y cada elemento de un arreglo que contiene objetos o arreglos va en su propia línea.
- Un arreglo de valores escalares puede quedar en una línea cuando cabe en un ancho legible (`"langs": ["es", "en"]`).
- Un objeto cuyos miembros son todos escalares puede quedar en una línea cuando representa un único valor con sus partes
  (`"local": { "md": "docs/readme-en.md" }`), con un espacio dentro de las llaves.
- Sin espacio antes de `:` y un espacio después. Sin espacio antes de `,`.
- Objeto vacío `{}` y arreglo vacío `[]`, sin espacios dentro.
- Sin líneas en blanco.

```json
{
	"general": {
		"langs": ["es", "en"],
		"paths": {
			"local": { "md": "docs/readme-en.md" },
			"remote": { "md": "main/docs/readme-en.md" }
		},
		"options": {}
	}
}
```

---

## 3. Claves

- Claves en inglés y en camelCase. Una sola palabra en minúscula es camelCase válido (`"filter"`, `"selectall"`).
- Una clave que reproduce un identificador externo (un `id` HTML, un nombre de archivo, una ruta, un código de idioma)
  conserva la forma de ese identificador (`"totp-activate"`, `"es"`).
- Las claves de un mismo objeto son únicas.

---

## 4. Valores

- Strings entre comillas dobles, como exige JSON; sin comas finales.
- Los booleanos y los números se escriben como valores JSON, no como strings (`true`, `400`, no `"true"`, `"400"`).
- `null` marca un valor intencionalmente vacío; una clave ausente significa "usar el valor por defecto".

---

## 5. Orden

- Los miembros siguen un orden con sentido, el mismo en todos los objetos de la misma clase: primero la identidad (`id`,
  `name`, `title`), luego el contenido, luego las colecciones anidadas.
- Los archivos de traducción (i18n) mantienen las mismas claves, en el mismo orden, en todos los idiomas de un mismo
  conjunto.

---

## Verificación

La salida vacía significa sin violaciones.

```bash
# §1 — indentación con espacios
grep -rnE '^ +[]"{}[]' {scope} --include="*.json"

# §2 — espacio antes de dos puntos, contenedores vacíos con espacios, líneas en blanco
grep -rnE "\" +:|\{ +\}|\[ +\]|^[[:space:]]*$" {scope} --include="*.json"

# §3 — claves en snake_case o PascalCase (revisión: los identificadores externos conservan su forma)
grep -rnoE "\"([a-z]+_[a-z_]+|[A-Z][A-Za-z]+)\" *:" {scope} --include="*.json"

# §4 — JSON inválido (comas finales, comillas simples, comentarios)
find {scope} -name "*.json" -exec sh -c 'python3 -m json.tool "$1" > /dev/null 2>&1 || echo "$1"' _ {} \;

# §5 — archivos de traducción de un mismo conjunto con claves distintas
# (comparar las rutas de claves ordenadas de cada archivo de idioma de un conjunto; cualquier diferencia es una violación)
```

## Revisión manual

- §2: los objetos y arreglos en una línea se limitan a los casos que la regla permite.
- §4: los booleanos y los números no van entre comillas.
- §5: el orden de los miembros es consistente entre objetos de la misma clase y entre idiomas.
