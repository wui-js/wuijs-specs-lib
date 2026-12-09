# Specs

Especificación general de las specs de WUIJS: cómo se nombran, organizan, versionan, adoptan en un proyecto y aplican.
Toda otra spec de esta librería presupone esta.

> Traducción de lectura. El texto normativo es `src/wui-js/specs/specs-0.3.md`.

## 1. Propósito

Las specs definen cómo se escribe el código y el contenido dirigido al usuario, y cómo se publican las librerías, en
cualquier proyecto WUIJS. Son universales: un proyecto nuevo las adopta sin modificarlas. Las reglas que solo tienen
sentido dentro de un proyecto viven en ese proyecto, no aquí.

---

## 2. Estructura

```
src/wui-js/specs/
├── specs-{version}.md
├── coding/
│   ├── {language}-{version}.md
│   └── {language}-{use}-{version}.md
├── content/
│   └── {language}-{version}.md
└── release/
    └── {topic}-{version}.md
```

- `coding/` contiene las reglas para escribir código, un lenguaje por archivo.
- `content/` contiene las reglas para el texto dirigido al usuario, un idioma por archivo (ej: `lang-es`).
- `release/` contiene las reglas para publicar librerías, un tema por archivo (ej: `versioning`).

---

## 3. Nomenclatura

- `{language}-{version}.md`: reglas generales de un lenguaje. Aplican a todo archivo de ese lenguaje dentro del alcance
  del proyecto: indentación, saltos de línea, nombres de clases, variables, funciones y métodos, declaraciones,
  comparaciones.
- `{language}-{use}-{version}.md`: reglas de un uso particular del lenguaje (ej: `js-fragments`). Aplican solo a los
  archivos de ese uso y presuponen el archivo general del lenguaje.
- `{language}` es el identificador de la extensión del archivo en minúscula (`js`, `css`, `html`, `json`, `md`, `py`,
  `sh`, `sql`, `go`, `java`, `swift`). Un identificador cubre todas las extensiones del mismo lenguaje (`html` cubre
  `.html` y `.htm`).
- `{use}` es una palabra o frase en kebab-case, en plural cuando nombra un tipo de archivo (`fragments`, `pages`,
  `components`).
- `{topic}-{version}.md`: reglas de un aspecto de la publicación de una librería. `{topic}` es una palabra o frase en
  kebab-case que nombra ese aspecto (`versioning`).
- `{version}` es `X.Y` (ver §9).

---

## 4. Precedencia

- Un archivo `{language}-{use}` extiende o restringe su archivo `{language}`. Nunca lo repite.
- Un proyecto puede agregar sus propias reglas transversales y sus propias specs (ver §6). Puede precisar una regla
  universal, nunca eximirse de ella.
- Cuando dos reglas entran en conflicto, gana la más específica: spec del proyecto sobre `{language}-{use}`,
  `{language}-{use}` sobre `{language}`.

---

## 5. Inclusión

Una spec pertenece a esta librería cuando aplica a dos o más proyectos, o a cualquier proyecto nuevo de su tipo. Una
spec que depende de la estructura de un solo proyecto se queda en ese proyecto.

Todo proyecto que usa un lenguaje debe adoptar la spec general de ese lenguaje. Los archivos generados, mantenidos por
un IDE o copiados de terceros no quedan cubiertos; el proyecto los lista como exclusiones en su `CODING.md`.

---

## 6. Adopción en un proyecto

1. El proyecto mantiene una copia de cada spec que usa, con el mismo nombre versionado, en su directorio de specs.
2. Las copias nunca se editan dentro del proyecto. Un cambio va primero a esta librería y llega al proyecto como una
   versión nueva.
3. El proyecto tiene un `CODING.md` en la raíz de su directorio de specs con:
   - **Alcance**: las rutas a las que aplican las specs, y las rutas y archivos excluidos.
   - **Specs**: las specs habilitadas con sus versiones.
   - **Verificación**: el comando que valida cada extensión y uso, con `{scope}` resuelto.
   - **Reglas transversales**: las reglas propias del proyecto que aplican a todo lenguaje.
   - **Explicaciones**: dónde viven las razones de las decisiones no obvias (§8), ya que nunca viven en el código.
   - **Specs del proyecto**: las specs que viven solo en este proyecto.
4. Actualizar una spec en un proyecto es un cambio explícito: reemplazar la copia, actualizar `CODING.md` y validar el
   código contra la versión nueva.

---

## 7. Validación

La validación aplica al crear o modificar un archivo de código, y cuando se pide revisar el proyecto contra sus specs.
Un archivo no está terminado hasta que pasa su validación.

1. Leer `CODING.md` y todas las specs que habilita, no solo la del archivo en revisión.
2. Ejecutar todos los comandos de la sección `Verification` de cada spec aplicable sobre el alcance definido en
   `CODING.md`. Cuando una herramienta aplica correcciones determinísticas, aplicarlas antes de la revisión manual.
3. Recorrer la sección `Manual review` de cada spec aplicable. Pasar los comandos cubre solo la parte automatizable de
   una spec.
4. Reportar el resultado como tabla: spec, regla, estado (✅ / ❌), detalle con archivo y línea.

La validación nunca se reemplaza por una revisión narrativa sola, por muestreo, ni por repartir los archivos sin
verificar la cobertura completa.

---

## 8. Reglas transversales

Reglas que aplican a todo lenguaje y no se repiten en las specs de cada lenguaje.

1. **Comentarios**: un comentario solo puede rotular, con una línea que marca un bloque o un grupo. Nunca explica.
2. La razón detrás de una decisión no obvia no vive en el código. El `CODING.md` de cada proyecto define dónde va (por
   ejemplo, un codemap o la documentación del proyecto).
3. Un comentario de más de una línea es una explicación por construcción, por lo que no se permite.
4. Excepción: una directiva dirigida a una herramienta (`# shellcheck disable=...`, `//go:embed`, `/* stylelint-disable
   */`) es sintaxis, no un comentario.

Cada spec de lenguaje define solo la forma que toma su rótulo.

---

## 9. Versionado

- Cada spec tiene su propia versión `X.Y`, en su nombre de archivo.
- Un cambio en el significado de una regla (una regla agregada, eliminada o modificada) crea una versión nueva: el
  archivo anterior se archiva en `legacy/wui-js/specs/` bajo la misma categoría, y el nuevo lo reemplaza en `src/`.
- Un cambio que no altera el significado de ninguna regla (redacción, erratas, ejemplos) mantiene la versión. Una
  referencia a otra spec por su nombre versionado no es redacción: cambiar la versión que nombra crea una versión nueva
  de la spec que la contiene.
- Cada versión nueva tiene una entrada en el `CHANGELOG` de la librería.
- La versión de la librería sigue `release/versioning-0.1.md`. El contrato de esta librería es el conjunto de specs de
  `src/`: una spec eliminada es MAJOR, una spec nueva o una versión nueva de spec es MINOR, y un cambio que mantiene
  todas las versiones es PATCH.

---

## 10. Idioma

- Las specs se escriben en inglés. El archivo en inglés de `src/` es el único texto normativo.
- `docs/specs/` contiene una traducción al español de cada spec, solo de lectura. Replica el árbol de `src/` sin versión
  y con el sufijo `-es` (`docs/specs/coding/js-es.md`) y mantiene las mismas secciones y numeración.
- Una versión nueva actualiza su traducción al español en el mismo cambio.

---

## 11. Formato de una spec

1. Título con el lenguaje y, cuando corresponde, el uso.
2. Un párrafo de alcance: a qué archivos aplica la spec.
3. Secciones numeradas (`## 1.`, `## 2.`, ...), separadas por `---`, cada una con su regla y, cuando sirve, ejemplos
   `correct` e `incorrect`.
4. Sin rutas, nombres de repositorio ni herramientas de proyecto. Un comando se refiere a los archivos en revisión como
   `{scope}`.
5. Una sección final `Verification` con los comandos de las reglas automatizables. Salida vacía = sin violaciones.
6. Una sección final `Manual review` con las reglas que requieren leer el código.

En las traducciones, estas secciones se titulan `Verificación` y `Revisión manual`.

---

## Verificación

```bash
# §3 — nombres de archivo de spec fuera de convención
find src/wui-js/specs -name "*.md" | grep -Ev "/specs-[0-9]+\.[0-9]+\.md$|/(coding|content|release)/[a-z]+(-[a-z]+)*-[0-9]+\.[0-9]+\.md$"

# §10 — traducciones al español faltantes
find src/wui-js/specs -name "*.md" | sed -E 's#^src/wui-js/specs/#docs/specs/#; s#-[0-9]+\.[0-9]+\.md$#-es.md#' | while read f; do [ -f "$f" ] || echo "$f"; done

# §11 — rutas o nombres de repositorio dentro de una spec
grep -rnE "wuijs-[a-z]+(-lib)?|src/www|harness/" src/wui-js/specs | grep -v "^src/wui-js/specs/specs-0.3.md:"
```

## Revisión manual

- §4: un archivo `{language}-{use}` no repite reglas de su archivo `{language}`.
- §5: toda spec de la librería aplica a dos o más proyectos.
- §8: ningún comentario explica; un comentario es una línea que rotula un bloque o un grupo.
- §10: cada traducción al español tiene las mismas secciones y numeración que su archivo en inglés y está al día.
