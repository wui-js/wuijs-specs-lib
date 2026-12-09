# Publicación — Versionado

Reglas para las versiones de toda librería WUIJS publicada como paquete, y de las unidades que contiene (componentes,
plugins, vistas, clases de datos, temas).

> Traducción de lectura. El texto normativo es `src/wui-js/specs/release/versioning-0.1.md`.

## 1. Versión de librería y versión de unidad

- La versión de librería es `MAJOR.MINOR.PATCH` (Semantic Versioning 2.0.0). Describe el contrato público del paquete
  (§2).
- La versión de unidad es `X.Y`. Describe la historia de una unidad y vive en su nombre de archivo, su encabezado y su
  campo `static version`.
- Las dos versiones son independientes. Una versión de librería nunca se deriva de una versión de unidad, y una versión
  de unidad nunca se deriva de una versión de librería.

---

## 2. Contrato público

El contrato público de una librería es todo elemento del que un consumidor puede depender:

1. Las clases exportadas y sus miembros públicos estáticos y de instancia: nombres, parámetros, valores de retorno,
   eventos y callbacks.
2. Los puntos de entrada del paquete (especificadores de `exports`) y los archivos a los que resuelven.
3. Las clases CSS y los atributos `data-*` documentados.
4. Las propiedades personalizadas CSS declaradas en los archivos `.root.css`: nombre y significado.
5. Las extensiones que la librería agrega a clases que no le pertenecen (por ejemplo `HTMLElement.prototype.wuiFadein`).
6. Los tokens de tema.

Un elemento que la documentación no describe no es parte del contrato.

---

## 3. Incrementos

Cada publicación incrementa la versión de librería una vez, en el nivel más alto que aplica:

| Nivel | Cambio |
| --- | --- |
| MAJOR | Se elimina o renombra un elemento del contrato. Una firma o un significado cambia de forma incompatible. Se elimina o renombra una propiedad personalizada CSS. Cambia un punto de entrada. Sube el major mínimo de una dependencia par. Cambia el formato de módulo. |
| MINOR | Se agrega un elemento al contrato. Se agrega una propiedad personalizada CSS. Se agrega una unidad. Cambia el valor por defecto de una propiedad personalizada CSS. Se depreca un elemento. |
| PATCH | Se corrige un defecto sin cambio en el contrato. |

- El cambio en el contrato decide el nivel. El incremento de una versión de unidad no lo decide.
- No se permite una publicación sin un cambio en su propia librería.

correct: WUIForm 0.18 → 0.19 agrega la propiedad de campo `class` → librería MINOR.

incorrect: la versión de librería cambia porque otra librería publicó una versión nueva.

---

## 4. Versión major cero

- `0.y.z` es solo para el desarrollo inicial.
- Una librería cuyo contrato usa otra librería o una aplicación está en `1.0.0` o superior.

---

## 5. Dependencias entre librerías

1. Una librería declara en `peerDependencies` toda otra librería WUIJS que usa. Usar significa: importar una clase,
   extender una clase, leer una propiedad personalizada CSS o mapear un token de tema.
2. Una librería WUIJS nunca se declara en `dependencies`, para que una aplicación nunca instale dos copias de ella.
3. El rango es `^{major}.{minor}.0`, donde `{major}.{minor}` es la versión más baja con la que se probó la librería.
4. `peerDependencies` es el único registro de compatibilidad. Toda tabla de compatibilidad se genera desde ese registro,
   nunca se escribe a mano.
5. Las dependencias son acíclicas. Una librería nunca usa el contrato de una librería que depende de ella.
6. Antes de cada publicación, la librería se prueba con la versión más baja de cada rango de dependencia par.

---

## 6. Compatibilidad en ejecución

Una unidad que extiende una clase de otra librería declara la versión de unidad más baja que soporta, y la verifica al
cargar:

```js
static requires = { WUIForm: "0.18" };
```

- Si la clase no existe, o su `static version` es menor, la unidad lanza un `Error` con el nombre de la clase, la
  versión requerida y la versión encontrada.
- La verificación se ejecuta antes de aplicar la extensión.

---

## 7. Deprecación y registro de cambios

1. Un elemento se depreca en una publicación MINOR al menos una publicación antes de eliminarlo en una publicación
   MAJOR. La documentación muestra su reemplazo.
2. Cada versión de librería tiene una entrada en el `CHANGELOG` con su fecha.
3. Una entrada MAJOR comienza con una sección `Breaking changes`. Cada ítem nombra el elemento y el paso de migración.
4. Cada versión publicada tiene un tag anotado `v{version}` en el commit publicado.

---

## Verificación

```bash
# §1 — versión de librería fuera de formato
grep -vEx '[0-9]+\.[0-9]+\.[0-9]+' {scope}/VERSION

# §1 — la versión del paquete difiere de VERSION
node -e "const p=require('{scope}/package.json');const v=require('fs').readFileSync('{scope}/VERSION','utf8').trim();if(p.version!==v)console.log(p.version,'!=',v)"

# §5.2 / §5.3 — librería WUIJS en dependencies, o rango de dependencia par fuera de formato
node -e "const p=require('{scope}/package.json');Object.keys(p.dependencies||{}).filter(n=>n.startsWith('@wui-js/')).forEach(n=>console.log('dependencies:',n));Object.entries(p.peerDependencies||{}).filter(([n,r])=>n.startsWith('@wui-js/')&&!/^\^\d+\.\d+\.0$/.test(r)).forEach(([n,r])=>console.log('range:',n,r))"

# §7.2 — sin entrada de changelog para la versión actual
v=$(cat {scope}/VERSION); grep -q "^## \[v$v\]" {scope}/docs/CHANGELOG-en.md || echo "no entry for v$v"
```

## Revisión manual

- §3: cada cambio de la publicación tiene el nivel correcto, y la versión se incrementa una vez en el nivel más alto.
- §3: la publicación tiene al menos un cambio en su propia librería.
- §5.1: todo uso de otra librería WUIJS tiene una dependencia par.
- §5.5: el grafo de dependencias no tiene ciclos.
- §5.6: la librería se probó con la versión más baja de cada rango de dependencia par.
- §6: cada unidad que extiende una clase de otra librería declara y verifica `static requires`.
- §7.3: una entrada MAJOR comienza con `Breaking changes`, con un paso de migración para cada ítem.
