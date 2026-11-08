# SQL

General rules for SQL. They apply to every `.sql` file in the project scope: application queries, installation scripts
and migrations. The rules of each of those uses belong to the project.

## 1. Header

SQL files have no header. The file name is enough documentation.

---

## 2. Indentation

Indentation uses the tab character `\t`. Subordinate clauses (`FROM`, `JOIN`, `WHERE`, `SET`, `VALUES`, `ON CONFLICT`,
`DO UPDATE SET`, `RETURNING`) are indented one level from the root statement. Additional conditions inside `WHERE` are
indented one more level.

```sql
SELECT t.id, t.user_id, u.timezone
	FROM user_action_tokens t
	JOIN users u ON u.id = t.user_id
	WHERE t.token = $1
		AND t.action = $2
		AND t.used IS NULL
```

---

## 3. Letter case

Reserved words are in **UPPERCASE**. Identifiers (tables, columns, aliases) are in **lowercase snake_case**.

```sql
/* correct */
SELECT id, email
	FROM users
	WHERE active = TRUE

/* incorrect */
select id, email from users where active = true
```

---

## Verification

```bash
# §2 — indentation with spaces
grep -rnE "^( {2}| {4})" {scope} --include="*.sql"

# §3 — lowercase reserved words at the start of a clause
grep -rnE "^[[:space:]]*(select|from|join|where|and|or|set|insert|update|delete|returning|on conflict)([^[:alnum:]_]|$)|^[[:space:]]*values[[:space:]]*\(" {scope} --include="*.sql"
```

## Manual review

- §2: indentation of subordinate clauses and conditions.
- §3: reserved words and identifiers in the middle of a line.
