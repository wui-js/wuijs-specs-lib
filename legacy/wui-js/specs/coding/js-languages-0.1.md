# JS languages

Rules for language files: the files that `WUILanguage` loads, in its `js` mode (`.js`) or its `json` mode (`.json`).
They extend and restrict `js-0.1`; they do not repeat it. They declare no classes, so only indentation, line breaks and
identifier naming apply from `js-0.1`.

## 1. Format

- A `.js` language file returns an object literal with `return { ... }`; it is not an ES module.
- A `.json` language file is a single JSON object.

Both forms hold the same key structure (§2). The page class gives `WUILanguage` the list of sets to load, and all of
them are merged into a single `langdata` object.

---

## 2. Key structure

The object starts with the namespace of the file (one level per segment of the project's prefix), and below it the
first-level groups, chosen from this set:

| Group         | Content                                    |
| ------------- | ------------------------------------------ |
| `fieldsets`   | titles of form fieldsets                   |
| `fields`      | labels of form fields                      |
| `options`     | texts of the options of a selector or list |
| `titles`      | titles of sections or modals               |
| `menu`        | labels of menu options                     |
| `messages`    | texts of messages to the user              |
| `validations` | texts of validation errors, by field       |
| `buttons`     | labels of buttons                          |
| `contents`    | texts of the content of a page             |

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

Keys are in camelCase.

---

## 3. Validation keys

The keys of `validations` replicate the structure of the validation arrays returned by the backend:
`validations.{group}.{action}.{validationKey}`, where `{validationKey}` is the same string the backend returns.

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

## 4. File naming

```
{namespace}-{lang}.js     →   example-base-en.js
{namespace}-{lang}.json   →   example-base-es.json
```

`{lang}` is the language code in lowercase (`en`, `es`). Every set has one file per language of the project, with the
same keys.

---

## Verification

```bash
# §1 — invalid JSON language files
find {scope} -name "*.json" | while read f; do python3 -m json.tool "$f" >/dev/null 2>&1 || echo "$f"; done

# §2 — first-level groups outside the allowed set (the group level is the first one whose keys intersect the set)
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

# §4 — key parity between the languages of a set (prints the sets whose key paths differ)
find {scope} -name "*-en.json" | while read en; do es="${en%-en.json}-es.json"; [ -f "$es" ] || continue; python3 -c "import json,sys
def paths(d,p=''):
	return {q for k,v in d.items() for q in ([p+k] if not isinstance(v,dict) else paths(v,p+k+'.'))}
a,b=(paths(json.load(open(f))) for f in sys.argv[1:])
a==b or print(sys.argv[1])" "$en" "$es"; done
```

## Manual review

- §2: each key sits in the right group of the set (the command only detects groups outside the set).
- §3: validation keys replicate the backend structure.
