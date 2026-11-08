# JS languages

Reglas para los archivos de idioma: los archivos que `WUILanguage` carga, en su modo `js` (`.js`) o su modo `json`
(`.json`). Extienden y restringen `js-0.1`; no lo repiten. No declaran clases, así que de `js-0.1` solo aplican la
indentación, los saltos de línea y la nomenclatura de identificadores.

> Traducción de lectura. El texto normativo es `src/wui-js/specs/coding/js-languages-0.1.md`.

## 1. Formato

- Un archivo de idioma `.js` retorna un objeto literal con `return { ... }`; no es un módulo ES.
- Un archivo de idioma `.json` es un único objeto JSON.

Ambas formas contienen la misma estructura de claves (§2). La clase de la página le entrega a `WUILanguage` la lista de
sets a cargar, y todos se mezclan en un único objeto `langdata`.

---

## 2. Estructura de claves

El objeto comienza con el namespace del archivo (un nivel por segmento del prefijo del proyecto), y debajo los grupos de
primer nivel, elegidos de este conjunto:

| Grupo         | Contenido                                     |
| ------------- | --------------------------------------------- |
| `fieldsets`   | títulos de los fieldsets de formulario        |
| `fields`      | etiquetas de los campos de formulario         |
| `options`     | textos de las opciones de un selector o lista |
| `titles`      | títulos de secciones o modales                |
| `menu`        | etiquetas de las opciones de menú             |
| `messages`    | textos de los mensajes al usuario             |
| `validations` | textos de errores de validación, por campo    |
| `buttons`     | etiquetas de botones                          |
| `contents`    | textos del contenido de una página            |

```json
{
	"example": {
		"base": {
			"fields": { ... },
			"titles": { ... },
			"messages": { ... },
			"validations": { ... },
			"buttons": { ... }
		}
	}
}
```

Las claves van en camelCase.

---

## 3. Claves de validación

Las claves de `validations` replican la estructura de los arreglos de validación que retorna el backend:
`validations.{group}.{action}.{validationKey}`, donde `{validationKey}` es el mismo string que retorna el backend.

```json
"validations": {
	"auth": {
		"signin": {
			"usernameEmpty": "...",
			"credentialsInvalid": "..."
		}
	}
}
```

---

## 4. Nomenclatura de archivos

```
{namespace}-{lang}.js     →   example-base-en.js
{namespace}-{lang}.json   →   example-base-es.json
```

`{lang}` es el código de idioma en minúscula (`en`, `es`). Cada set tiene un archivo por idioma del proyecto, con las
mismas claves.

---

## Verificación

```bash
# §1 — archivos de idioma JSON inválidos
find {scope} -name "*.json" | while read f; do python3 -m json.tool "$f" >/dev/null 2>&1 || echo "$f"; done

# §2 — grupos de primer nivel fuera del conjunto permitido (el nivel de grupos es el primero cuyas claves intersectan el conjunto)
find {scope} \( -name "*-en.json" -o -name "*-es.json" \) | xargs python3 -c 'import json,sys
G={"fieldsets","fields","options","titles","menu","messages","validations","buttons","contents"}
for p in sys.argv[1:]:
 l=[json.load(open(p,encoding="utf-8"))]
 while l:
  k=set().union(*(d.keys() for d in l))
  if k&G:
   [print(p+": "+x) for x in sorted(k-G)]
   break
  l=[v for d in l for v in d.values() if isinstance(v,dict)]'

# §4 — paridad de claves entre los idiomas de un set (imprime los sets cuyas rutas de claves difieren)
find {scope} -name "*-en.json" | while read en; do es="${en%-en.json}-es.json"; [ -f "$es" ] || continue; python3 -c "import json,sys
def paths(d,p=''):
	return {q for k,v in d.items() for q in ([p+k] if not isinstance(v,dict) else paths(v,p+k+'.'))}
a,b=(paths(json.load(open(f))) for f in sys.argv[1:])
a==b or print(sys.argv[1])" "$en" "$es"; done
```

## Revisión manual

- §2: cada clave está en el grupo correcto del conjunto (el comando solo detecta grupos fuera del conjunto).
- §3: las claves de validación replican la estructura del backend.
