[English](https://github.com/wui-js/wuijs-specs-lib/blob/main/docs/CHANGELOG-en.md) |
[Español](https://github.com/wui-js/wuijs-specs-lib/blob/main/docs/CHANGELOG-es.md)
---

# Change Log

## [v0.4.0] - 2026-12-08

Features:

1. Added `release/versioning` spec `0.1`: the library version is `MAJOR.MINOR.PATCH` (Semantic Versioning) and describes the public contract of the package; the unit version `X.Y` is independent (§1); definition of the public contract (§2); increment levels decided by the change to the contract (§3); major version zero only for initial development (§4); dependencies between libraries in `peerDependencies` with range `^{major}.{minor}.0`, never in `dependencies`, acyclic (§5); runtime check with `static requires` (§6); deprecation, `Breaking changes` section and annotated tags (§7).
2. Updated `specs` spec to `0.3`: new `release/` category with `{topic}-{version}.md` files (§2, §3); the library version follows `release/versioning-0.1.md` and no longer follows the highest spec version (§9); the §3 verification accepts `release/`.

## [v0.3.0] - 2026-12-05

Features:

1. Updated `js` spec to `0.2`: the verb + noun example changes from `#signinProvider()` to `selectPlan()` (§4.1); object literal properties whose value is a variable of the same name use the shorthand form (§9); a private method with the same name as a public one goes immediately after it (§10).
2. Updated `js-components` spec to `0.2`: references to `js-0.2`; the `#rafThrottle()`, `#runTransition()`, `#cancelTransition()` and `#completeTransition()` helpers close group [11] of the canonical order, as private methods; a private method named like a public one takes its position (§7); group [11] is renamed "Private computation methods and helpers" and defines a helper: a private method used from more than one place or that replaces duplicated code, which goes after the computation methods (§7 [11]); any other private method that creates elements is named `#build{Noun}()`, never `#create`, `#make` or `#render` (§7 [8]).
3. Updated `js-fragments` spec to `0.3`: `Page` as a fragment `id` suffix, next to `Panel` (§8); the declaration order places more families (§3): `#build{Thing}()`, `#print{Thing}()`, `#fill{Thing}()` and `#store{Thing}()` in the first span, next to `addHtml()`; `#{value}Text()` and `#{value}Label()` with the formatters; `is*()` and `#read{Thing}()` with the `get*` methods; `#load{Thing}()` with `load()`; the public `add*()`, `remove*()`, `clear()`, `next()`, `expand*()`, `collapse*()` and `save*()` with `open()`; and the private `#send()`, `#remove{Thing}()`, `#save{Thing}()`, `#leave()` and `#apply{Thing}()` in the submission block. A name that matches no phase is a finding; references to `js-0.2` and `js-pages-0.3`.
4. Updated `js-languages` spec to `0.2`: references to `js-0.2`.
5. Updated `js-pages` spec to `0.3`: references to `js-0.2` and `js-fragments-0.3`; the page files are named `[{namespace}-]{group}` without the ui, which the directory gives; the page reads its `.json` when it starts, and a condition of an entry that a JSON value cannot express is resolved by a private method of the page class, by the fragment's `id` (§3, §6).

## [v0.2.0] - 2026-11-10

Features:

1. Updated `specs` spec to `0.2`: a reference to another spec by its versioned name counts as a change that creates a new version (§9).
2. Updated `css` spec to `0.2`: reference to `specs-0.2.md`; `-webkit-box-pack` accepted as a prefixed property without a standard equivalent (§6) and placed after `-webkit-box-orient` in the order of §5.2.5.
3. Updated `css-components` spec to `0.2`: references to `css-0.2.md`.
4. Updated `java` spec to `0.2`: reference to `specs-0.2.md`.
5. Updated `js-fragments` spec to `0.2`: change detection (§9) with `#saved`, `#getValues()`, `#getValuesChanged()` and `#getValuesFilled()`, dictionary (§2), declaration order (§3), `load()` (§5) and `#onSuccess` (§7.5); reference to `js-pages-0.2`.
6. Updated `js-pages` spec to `0.2`: references to `js-fragments-0.2`.
7. Updated `sh` spec to `0.2`: reference to `specs-0.2.md`.
8. Updated `swift` spec to `0.2`: reference to `specs-0.2.md`.

## [v0.1.0] - 2026-11-07

Features:

1. Initial version.
