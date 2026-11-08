# GO

Reglas generales para Go. Aplican a todo archivo `.go` del alcance del proyecto.

> Traducción de lectura. El texto normativo es `src/wui-js/specs/coding/go-0.1.md`.

## 1. Cabecera

Los archivos Go no llevan cabecera. El nombre del archivo basta como documentación.

---

## 2. Indentación

La indentación usa el carácter tabulador `\t`.

---

## 3. Saltos de línea

- El separador es **una sola línea en blanco, nunca dos o más seguidas**, en cualquier parte del archivo.
- Una línea en blanco entre los bloques `import`, `const`, `var`, `type` y `func`.
- Una línea en blanco entre funciones consecutivas.
- **Ninguna línea en blanco dentro del cuerpo de una función, sin excepción**: ni al inicio, ni al final, ni entre
  etapas lógicas (parsear, validar, consultar, responder), por larga que sea la función.

---

## 4. Nomenclatura de identificadores

Los identificadores (variables, parámetros, funciones, métodos) van en inglés. Variables y parámetros en camelCase.

---

## 5. Nomenclatura de funciones y métodos

### 5.1. Visibilidad

- **Exportados** (alcanzables fuera del paquete): `PascalCase` (`ValidateToken`, `ResetPassword`).
- **No exportados** (internos al paquete): `camelCase` (`extractNick`, `writeJSON`).

### 5.2. Convención de Go sobre `{verbo}{Sustantivo}`

La regla `{verb}{Noun}` de los demás lenguajes **no** aplica a Go: gana la convención de Go. Un getter se nombra según
lo que devuelve, sin `Get` (`Owner()`, no `GetOwner()`). Una función que realiza una acción comienza con un verbo que la
nombra, seguido del sujeto sobre el que opera; los nombres siguientes son típicos, no obligatorios.

```
writeJSON            → escribe una respuesta JSON
writeError           → escribe una respuesta de error HTTP
extractClientIP      → extrae la IP del cliente desde la request
toNullStr            → convierte un string vacío en nil
buildAuthURL         → construye una URL de autorización
fetchUser            → obtiene el perfil de un usuario desde una API externa
handleCallback       → procesa un callback externo
issueToken           → genera y firma un token
upsertUser           → inserta o actualiza un usuario
```

La convención propia de Go mantiene las siglas en mayúscula (`writeJSON`, `extractClientIP`); tiene precedencia sobre la
regla de siglas de los demás lenguajes.

### 5.3. Excepciones aceptadas

- **Auxiliares cortos de configuración**: `configInt`, `configBool`. Go desaconseja el prefijo `get` en los getters; el
  nombre del tipo ya describe la acción.
- **Handlers HTTP de una palabra**: `signup`, `signin`, `signout`, `me`, cuando el nombre de la acción se explica solo.
- **Constructor**: `New{Type}` (`NewHandler`), convención obligatoria de Go.
- **Router**: `Mount`, la convención estándar de routers.
- **Middleware que impone una condición**: `require{Condition}` (`requireAuth`), el nombre idiomático para el middleware
  que exige una condición o aborta.

### 5.4. Prefijos de verbo recomendados

| Prefijo    | Uso                                                          |
| ---------- | ------------------------------------------------------------ |
| `write`    | Escribe en un `http.ResponseWriter`                          |
| `extract`  | Extrae un valor de una estructura, un string o un contexto   |
| `to`       | Convierte o transforma un valor                              |
| `build`    | Construye un valor complejo (URL, query, struct) sin efectos |
| `fetch`    | Obtiene datos de una fuente externa (HTTP, red)              |
| `redirect` | Emite una redirección HTTP                                   |
| `handle`   | Procesa un evento o callback externo                         |
| `request`  | Inicia un flujo originado por el usuario                     |
| `issue`    | Genera un artefacto (token, código)                          |
| `upsert`   | Inserta o actualiza en una base de datos                     |
| `send`     | Envía una comunicación externa (email, ...)                  |
| `exchange` | Intercambia un código o token con un proveedor externo       |
| `validate` | Valida una entrada y devuelve `bool` o un error              |

---

## 6. Imports

Los imports se agrupan en tres bloques separados por una línea en blanco, en este orden:

```go
import (
	"context"
	"net/http"

	"github.com/go-chi/chi/v5"

	"example/api/internal/core/config"
)
```

1. Biblioteca estándar.
2. Dependencias externas.
3. Paquetes internos del módulo.

Los grupos no se mezclan.

---

## 7. Declaraciones

Las declaraciones `const`, `var` y `type` de un archivo van al inicio del archivo, sin excepción: no entre funciones, ni
más abajo por su primer uso. Orden:

1. Valores `const`.
2. Valores `var`.
3. Tipos y structs `type`.
4. Funciones auxiliares `func`.
5. Métodos `func`.

---

## 8. Manejo de errores

- **Retorno temprano**: valida y retorna de inmediato ante el error, sin un `else` anidado.
- **Envoltura**: los errores que se propagan hacia arriba reciben contexto con `fmt.Errorf("context: %w", err)`.
- **Errores ignorados deliberadamente**: `_` solo cuando el error es genuinamente irrelevante.
- En los handlers HTTP, un error no se registra en el log y se devuelve al cliente a la vez: los errores internos se
  registran, los errores de validación se responden al cliente.

---

## 9. Contexto

- Dentro de un handler HTTP, toda operación de base de datos o de red recibe `r.Context()`, no `context.Background()`.
- `context.Background()` se reserva para goroutines desacopladas del ciclo de vida de la request (tareas asíncronas
  iniciadas con `go func()`).

---

## 10. SQL embebido

Las consultas SQL no se escriben como strings en línea en los handlers ni en la lógica de negocio. Toda consulta vive en
un archivo `.sql` externo, en un subdirectorio `sql/` del paquete que la posee, y se embebe en el binario con
`//go:embed`.

---

## 11. Nomenclatura de archivos

Los archivos `.go` se nombran en minúsculas. Los nombres compuestos usan guion (`daily-logger.go`). Cada archivo agrupa
un solo rol o responsabilidad dentro de su paquete.

**Excepción: archivos de test.** Un test de Go termina en `_test.go`, porque la toolchain solo reconoce ese sufijo. El
resto del nombre sigue la regla: `daily-logger_test.go` es válido, `daily_logger_test.go` no. El guion bajo se acepta
solo en ese sufijo.

---

## Verificación

```bash
# §2 — indentación con espacios
grep -rnE "^( {2}| {4})" {scope} --include="*.go"

# §3 — dos o más líneas en blanco consecutivas
find {scope} -name "*.go" | xargs awk 'FNR==1{b=0} /^[ \t]*$/{if(b){print FILENAME":"FNR}; b=1; next} {b=0}'

# §9 — context.Background() (revisa: válido solo dentro de goroutines desacopladas)
grep -rnE "context\.Background\(\)" {scope} --include="*.go"

# §11 — nombres de archivo con guion bajo fuera del sufijo _test.go
find {scope} -name "*_*.go" ! -name "*_test.go"; find {scope} -name "*_*_test.go"
```

## Revisión manual

- §3: líneas en blanco dentro de cuerpos de función.
- §5: los nombres siguen la convención de Go (getters sin `Get`); una función que realiza una acción la nombra con un
  verbo.
- §7: orden y posición de las declaraciones.
- §8: manejo de errores.
- §10: strings SQL en línea.
