# SQL

Reglas generales para SQL. Aplican a todo archivo `.sql` del alcance del proyecto: consultas de la aplicación, scripts
de instalación y migraciones. Las reglas de cada uno de esos usos pertenecen al proyecto.

> Traducción de lectura. El texto normativo es `src/wui-js/specs/coding/sql-0.1.md`.

## 1. Cabecera

Los archivos SQL no llevan cabecera. El nombre del archivo basta como documentación.

---

## 2. Indentación

La indentación usa el carácter tabulador `\t`. Las cláusulas subordinadas (`FROM`, `JOIN`, `WHERE`, `SET`, `VALUES`, `ON
CONFLICT`, `DO UPDATE SET`, `RETURNING`) se indentan un nivel respecto de la sentencia raíz. Las condiciones adicionales
dentro de `WHERE` se indentan un nivel más.

```sql
SELECT t.id, t.user_id, u.timezone
	FROM user_action_tokens t
	JOIN users u ON u.id = t.user_id
	WHERE t.token = $1
		AND t.action = $2
		AND t.used IS NULL
```

---

## 3. Mayúsculas y minúsculas

Las palabras reservadas van en **MAYÚSCULAS**. Los identificadores (tablas, columnas, alias) van en **snake_case
minúscula**.

```sql
/* correcto */
SELECT id, email
	FROM users
	WHERE active = TRUE

/* incorrecto */
select id, email from users where active = true
```

---

## Verificación

```bash
# §2 — indentación con espacios
grep -rnE "^( {2}| {4})" {scope} --include="*.sql"

# §3 — palabras reservadas en minúscula al inicio de una cláusula
grep -rnE "^[[:space:]]*(select|from|join|where|and|or|set|insert|update|delete|returning|on conflict)([^[:alnum:]_]|$)|^[[:space:]]*values[[:space:]]*\(" {scope} --include="*.sql"
```

## Revisión manual

- §2: indentación de las cláusulas subordinadas y de las condiciones.
- §3: palabras reservadas e identificadores a mitad de línea.
