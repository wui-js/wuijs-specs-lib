# GO

General rules for Go. They apply to every `.go` file in the project scope.

## 1. Header

Go files have no header. The file name is enough documentation.

---

## 2. Indentation

Indentation uses the tab character `\t`.

---

## 3. Line breaks

- The separator is **a single blank line, never two or more in a row**, anywhere in the file.
- A blank line between `import`, `const`, `var`, `type` and `func` blocks.
- A blank line between consecutive functions.
- **No blank lines inside a function body, without exception**: not at the start, not at the end, not between logical
  stages (parse, validate, query, respond), however long the function is.

---

## 4. Identifier naming

Identifiers (variables, parameters, functions, methods) are in English. Variables and parameters in camelCase.

---

## 5. Function and method naming

### 5.1. Visibility

- **Exported** (reachable outside the package): `PascalCase` (`ValidateToken`, `ResetPassword`).
- **Unexported** (internal to the package): `camelCase` (`extractNick`, `writeJSON`).

### 5.2. Go convention over `{verb}{Noun}`

The `{verb}{Noun}` rule of the other languages does **not** apply to Go: Go convention wins. A getter is named after
what it returns, without `Get` (`Owner()`, not `GetOwner()`). A function that performs an action starts with a verb that
names it, followed by the subject it operates on; the names below are typical, not mandatory.

```
writeJSON            → writes a JSON response
writeError           → writes an HTTP error response
extractClientIP      → extracts the client IP from the request
toNullStr            → converts an empty string to nil
buildAuthURL         → builds an authorization URL
fetchUser            → gets a user profile from an external API
handleCallback       → processes an external callback
issueToken           → generates and signs a token
upsertUser           → inserts or updates a user
```

Go's own convention keeps acronyms in uppercase (`writeJSON`, `extractClientIP`); it takes precedence over the acronym
rule of the other languages.

### 5.3. Accepted exceptions

- **Short config helpers**: `configInt`, `configBool`. Go discourages the `get` prefix on getters; the type name already
  describes the action.
- **One-word HTTP handlers**: `signup`, `signin`, `signout`, `me`, when the action name explains itself.
- **Constructor**: `New{Type}` (`NewHandler`), Go's mandatory convention.
- **Router**: `Mount`, the standard router convention.
- **Enforcing middleware**: `require{Condition}` (`requireAuth`), the idiomatic name for middleware that enforces a
  condition or aborts.

### 5.4. Recommended verb prefixes

| Prefix     | Use                                                              |
| ---------- | ---------------------------------------------------------------- |
| `write`    | Writes to an `http.ResponseWriter`                               |
| `extract`  | Extracts a value from a structure, string or context             |
| `to`       | Converts or transforms a value                                   |
| `build`    | Builds a complex value (URL, query, struct) without side effects |
| `fetch`    | Gets data from an external source (HTTP, network)                |
| `redirect` | Emits an HTTP redirect                                           |
| `handle`   | Processes an external event or callback                          |
| `request`  | Starts a flow initiated by the user                              |
| `issue`    | Generates an artifact (token, code)                              |
| `upsert`   | Insert or update in a database                                   |
| `send`     | Sends an external communication (email, ...)                     |
| `exchange` | Exchanges a code or token with an external provider              |
| `validate` | Validates an input and returns `bool` or an error                |

---

## 6. Imports

Imports are grouped in three blocks separated by a blank line, in this order:

```go
import (
	"context"
	"net/http"

	"github.com/go-chi/chi/v5"

	"example/api/internal/core/config"
)
```

1. Standard library.
2. External dependencies.
3. Internal packages of the module.

Groups are not mixed.

---

## 7. Declarations

The `const`, `var` and `type` declarations of a file go at the start of the file, without exception: not between
functions, not further down because of their first use. Order:

1. `const` values.
2. `var` values.
3. `type` types and structs.
4. `func` helper functions.
5. `func` methods.

---

## 8. Error handling

- **Early return**: validate and return immediately on error, without a nested `else`.
- **Wrapping**: errors propagated upward are given context with `fmt.Errorf("context: %w", err)`.
- **Deliberately ignored errors**: `_` only when the error is genuinely irrelevant.
- In HTTP handlers, an error is not logged and returned to the client at the same time: internal errors are logged,
  validation errors are answered to the client.

---

## 9. Context

- Inside an HTTP handler, every database or network operation receives `r.Context()`, not `context.Background()`.
- `context.Background()` is reserved for goroutines detached from the request lifecycle (asynchronous tasks started with
  `go func()`).

---

## 10. Embedded SQL

SQL queries are not written as inline strings in handlers or business logic. Every query lives in an external `.sql`
file, in a `sql/` subdirectory of the package that owns it, and is embedded in the binary with `//go:embed`.

---

## 11. File naming

`.go` files are named in lowercase. Compound names use a hyphen (`daily-logger.go`). Each file groups a single role or
responsibility inside its package.

**Exception: test files.** A Go test ends in `_test.go`, because the toolchain only recognizes that suffix. The rest of
the name follows the rule: `daily-logger_test.go` is valid, `daily_logger_test.go` is not. The underscore is accepted
only in that suffix.

---

## Verification

```bash
# §2 — indentation with spaces
grep -rnE "^( {2}| {4})" {scope} --include="*.go"

# §3 — two or more consecutive blank lines
find {scope} -name "*.go" | xargs awk 'FNR==1{b=0} /^[ \t]*$/{if(b){print FILENAME":"FNR}; b=1; next} {b=0}'

# §9 — context.Background() (review: valid only inside detached goroutines)
grep -rnE "context\.Background\(\)" {scope} --include="*.go"

# §11 — file names with underscores outside the _test.go suffix
find {scope} -name "*_*.go" ! -name "*_test.go"; find {scope} -name "*_*_test.go"
```

## Manual review

- §3: blank lines inside function bodies.
- §5: names follow Go convention (getters without `Get`); a function that performs an action names it with a verb.
- §7: declaration order and position.
- §8: error handling.
- §10: inline SQL strings.
