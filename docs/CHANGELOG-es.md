[English](https://github.com/wui-js/wuijs-specs-lib/blob/main/docs/CHANGELOG-en.md) |
[Español](https://github.com/wui-js/wuijs-specs-lib/blob/main/docs/CHANGELOG-es.md)
---

# Registro de Cambios

## [v0.4.0] - 2026-12-08

Características:

1. Se agregó spec `release/versioning` `0.1`: la versión de librería es `MAJOR.MINOR.PATCH` (Semantic Versioning) y describe el contrato público del paquete; la versión de unidad `X.Y` es independiente (§1); definición del contrato público (§2); niveles de incremento según el cambio en el contrato (§3); versión major cero solo para el desarrollo inicial (§4); dependencias entre librerías en `peerDependencies` con rango `^{major}.{minor}.0`, nunca en `dependencies`, acíclicas (§5); verificación en ejecución con `static requires` (§6); deprecación, sección `Breaking changes` y tags anotados (§7).
2. Se actualizó spec `specs` a `0.3`: nueva categoría `release/` con archivos `{topic}-{version}.md` (§2, §3); la versión de la librería sigue `release/versioning-0.1.md` y deja de seguir la versión más alta de spec (§9); la verificación de §3 acepta `release/`.

## [v0.3.0] - 2026-12-05

Características:

1. Se actualizó spec `js` a `0.2`: el ejemplo de verbo + sustantivo pasa de `#signinProvider()` a `selectPlan()` (§4.1); las propiedades de un literal de objeto cuyo valor es una variable del mismo nombre usan la forma abreviada (§9); un método privado con el mismo nombre que uno público va inmediatamente después de él (§10).
2. Se actualizó spec `js-components` a `0.2`: referencias a `js-0.2`; los auxiliares `#rafThrottle()`, `#runTransition()`, `#cancelTransition()` y `#completeTransition()` cierran el grupo [11] del orden canónico, como métodos privados; el privado homónimo de un público toma su posición (§7); el grupo [11] pasa a llamarse "Métodos privados de cálculo y auxiliares" y define auxiliar: un método privado que se usa desde más de un lugar o que reemplaza código duplicado, y que va después de los métodos de cálculo (§7 [11]); cualquier otro método privado que crea elementos se nombra `#build{Sustantivo}()`, nunca `#create`, `#make` ni `#render` (§7 [8]).
3. Se actualizó spec `js-fragments` a `0.3`: `Page` como sufijo de `id` de un fragmento, junto a `Panel` (§8); el orden de declaración ubica más familias (§3): `#build{Cosa}()`, `#print{Cosa}()`, `#fill{Cosa}()` y `#store{Cosa}()` en el primer tramo, junto a `addHtml()`; `#{valor}Text()` y `#{valor}Label()` con los formateadores; `is*()` y `#read{Cosa}()` con los `get*`; `#load{Cosa}()` con `load()`; los públicos `add*()`, `remove*()`, `clear()`, `next()`, `expand*()`, `collapse*()` y `save*()` con `open()`; y los privados `#send()`, `#remove{Cosa}()`, `#save{Cosa}()`, `#leave()` y `#apply{Cosa}()` en el bloque de envío. Un nombre que no corresponde a ninguna fase es un hallazgo; referencias a `js-0.2` y `js-pages-0.3`.
4. Se actualizó spec `js-languages` a `0.2`: referencias a `js-0.2`.
5. Se actualizó spec `js-pages` a `0.3`: referencias a `js-0.2` y `js-fragments-0.3`; los archivos de la página se llaman `[{namespace}-]{group}`, sin la ui, que da el directorio; la página lee su `.json` al iniciar, y una condición de una entrada que un valor JSON no puede expresar la resuelve un método privado de la clase de la página, según el `id` del fragmento (§3, §6).

## [v0.2.0] - 2026-11-10

Características:

1. Se actualizó spec `specs` a `0.2`: una referencia a otra spec por su nombre versionado cuenta como un cambio que crea una versión nueva (§9).
2. Se actualizó spec `css` a `0.2`: referencia a `specs-0.2.md`; se acepta `-webkit-box-pack` como propiedad con prefijo sin equivalente estándar (§6) y se ubica tras `-webkit-box-orient` en el orden de §5.2.5.
3. Se actualizó spec `css-components` a `0.2`: referencias a `css-0.2.md`.
4. Se actualizó spec `java` a `0.2`: referencia a `specs-0.2.md`.
5. Se actualizó spec `js-fragments` a `0.2`: detección de cambios (§9) con `#saved`, `#getValues()`, `#getValuesChanged()` y `#getValuesFilled()`, diccionario (§2), orden de declaración (§3), `load()` (§5) y `#onSuccess` (§7.5); referencia a `js-pages-0.2`.
6. Se actualizó spec `js-pages` a `0.2`: referencias a `js-fragments-0.2`.
7. Se actualizó spec `sh` a `0.2`: referencia a `specs-0.2.md`.
8. Se actualizó spec `swift` a `0.2`: referencia a `specs-0.2.md`.

## [v0.1.0] - 2026-11-07

Características:

1. Versión inicial.
