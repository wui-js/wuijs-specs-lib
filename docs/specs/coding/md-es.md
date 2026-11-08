# MD

Reglas generales para Markdown. Aplican a los documentos `.md` del alcance del proyecto. Los archivos cuyo formato lo
fija la herramienta que los consume (un registro de cambios que sigue Keep a Changelog, los archivos de instrucciones de
agentes) los excluye el proyecto en su `CODING.md`.

> Traducción de lectura. El texto normativo es `src/wui-js/specs/coding/md-0.1.md`.

## 1. Títulos

Una línea en blanco antes y después de cada título (`#` a `######`), sin excepción. El `---` de cierre de un bloque de
front matter cuenta como la línea previa del título que le sigue.

Única excepción: un título en la primera línea del archivo no lleva línea en blanco antes.

---

## 2. Ancho de línea

Las líneas miden como máximo 120 caracteres, **fuera de tablas y bloques de código**. El límite no aplica a:

- Un bloque de front matter YAML: son datos estructurados, y partirlo rompe el parser que lo lee.
- Una fila de tabla (`| ... |`): una tabla ancha es legítima y no se divide en líneas.
- Una URL o una ruta de archivo sin espacios internos, cuando partirla es imposible sin insertar un carácter que cambia
  su significado.

El límite también es una meta: un párrafo se corta **tan lejos como el ancho lo permita**, no en un ancho cómodo
arbitrario. Una línea de prosa que aún tiene espacio para la primera palabra de la línea siguiente sin pasar de 120
desperdicia espacio, y el párrafo se lee como si tuviera cortes donde no los hay. La única excepción es un corte
deliberado usado como unidad de sentido: un ítem de lista por línea, o una enumeración corta.

```markdown
<!-- incorrecto: la línea 1 tenía espacio para "that" -->
The manifest declares every path of the project and the category
that applies to it.

<!-- correcto -->
The manifest declares every path of the project and the category that applies to it.
```

---

## 3. Tablas: alineación

Los `|` de cada columna se alinean verticalmente en el encabezado, la fila separadora y cada fila de datos. El ancho de
una columna es el máximo entre su encabezado, su separador y cada celda de esa columna en toda la tabla.

```markdown
| Short column | Column with longer content |
| ------------ | -------------------------- |
| a            | long example value         |
```

**`\|` es contenido, no separador de columna.** Una barra escapada pertenece a la celda que la contiene; dividir por
ella inventa columnas y corrompe la tabla. Es la forma de escribir una alternancia dentro de una celda (``
`<install\|update>` ``), y quien alinea la tabla divide solo por las barras que no están precedidas por `\`.

---

## 4. Tablas: fila separadora

Un espacio a cada lado del separador de cada columna (`| --- |`, nunca `|---|`). El separador se rellena con guiones
hasta el ancho del resto de la columna (§3), nunca tres guiones rellenados con espacios. `:` aparece solo cuando la
columna declara una alineación explícita: `:---` (izquierda), `---:` (derecha), `:---:` (centro).

---

## Verificación

```bash
# §2 — líneas de prosa de más de 120 caracteres (fuera de bloques de código, tablas y front matter)
find {scope} -name "*.md" | xargs python3 -c 'import sys
for p in sys.argv[1:]:
 c=f=0
 for n,l in enumerate(open(p,encoding="utf-8"),1):
  l=l.rstrip("\n")
  if n==1 and l=="---": f=1; continue
  if f:
   if l=="---": f=0
   continue
  if l.startswith("```"): c=not c; continue
  if not c and not l.startswith("|") and len(l)>120: print(p+":"+str(n))'

# §4 — celdas separadoras sin espacios
grep -rnE "\|-{3,}|-{3,}\|" {scope} --include="*.md"
```

## Revisión manual

- §1: líneas en blanco alrededor de los títulos.
- §2: dónde cortar una línea que pasó de 120 caracteres, y líneas que desperdician el ancho disponible.
- §3: alineación de columnas de cada tabla.
