# Release — Versioning

Rules for the versions of every WUIJS library published as a package, and of the units inside it (components,
plugins, views, data classes, themes).

## 1. Library version and unit version

- The library version is `MAJOR.MINOR.PATCH` (Semantic Versioning 2.0.0). It describes the public contract of the
  package (§2).
- The unit version is `X.Y`. It describes the history of one unit and lives in its file name, its header and its
  `static version` field.
- The two versions are independent. A library version is never derived from a unit version, and a unit version is
  never derived from a library version.

---

## 2. Public contract

The public contract of a library is every element that a consumer can depend on:

1. Exported classes and their public static and instance members: names, parameters, return values, events and
   callbacks.
2. The package entry points (`exports` specifiers) and the files that they resolve to.
3. The documented CSS classes and `data-*` attributes.
4. The CSS custom properties declared in `.root.css` files: name and meaning.
5. The extensions that the library adds to classes it does not own (for example `HTMLElement.prototype.wuiFadein`).
6. The theme tokens.

An element that the documentation does not describe is not part of the contract.

---

## 3. Increments

Each release increments the library version once, at the highest level that applies:

| Level | Change |
| --- | --- |
| MAJOR | An element of the contract is removed or renamed. A signature or a meaning changes in an incompatible way. A CSS custom property is removed or renamed. An entry point changes. The minimum major of a peer dependency rises. The module format changes. |
| MINOR | An element of the contract is added. A CSS custom property is added. A unit is added. The default value of a CSS custom property changes. An element is deprecated. |
| PATCH | A defect is fixed without a change to the contract. |

- The change to the contract decides the level. The increment of a unit version does not decide it.
- A release without a change to its own library is not allowed.

correct: WUIForm 0.18 → 0.19 adds the `class` field property → library MINOR.

incorrect: the library version changes because another library published a new version.

---

## 4. Major version zero

- `0.y.z` is for initial development only.
- A library whose contract is used by another library or by an application is at `1.0.0` or above.

---

## 5. Dependencies between libraries

1. A library declares every other WUIJS library that it uses in `peerDependencies`. Use means: import a class, extend
   a class, read a CSS custom property or map a theme token.
2. A WUIJS library is never declared in `dependencies`, so an application never installs two copies of it.
3. The range is `^{major}.{minor}.0`, where `{major}.{minor}` is the lowest version that the library was tested with.
4. `peerDependencies` is the only record of compatibility. Any compatibility table is generated from it, never written
   by hand.
5. Dependencies are acyclic. A library never uses the contract of a library that depends on it.
6. Before each release, the library is tested with the lowest version of each peer range.

---

## 6. Runtime compatibility

A unit that extends a class of another library declares the lowest unit version that it supports, and checks it when
it loads:

```js
static requires = { WUIForm: "0.18" };
```

- If the class does not exist, or its `static version` is lower, the unit throws an `Error` with the class name, the
  required version and the found version.
- The check runs before the extension is applied.

---

## 7. Deprecation and changelog

1. An element is deprecated in a MINOR release at least one release before it is removed in a MAJOR release. The
   documentation shows its replacement.
2. Each library version has a `CHANGELOG` entry with its date.
3. A MAJOR entry starts with a `Breaking changes` section. Each item names the element and the migration step.
4. Each published version has an annotated tag `v{version}` on the commit that was published.

---

## Verification

```bash
# §1 — library version out of format
grep -vEx '[0-9]+\.[0-9]+\.[0-9]+' {scope}/VERSION

# §1 — package version differs from VERSION
node -e "const p=require('{scope}/package.json');const v=require('fs').readFileSync('{scope}/VERSION','utf8').trim();if(p.version!==v)console.log(p.version,'!=',v)"

# §5.2 / §5.3 — WUIJS library in dependencies, or peer range out of format
node -e "const p=require('{scope}/package.json');Object.keys(p.dependencies||{}).filter(n=>n.startsWith('@wui-js/')).forEach(n=>console.log('dependencies:',n));Object.entries(p.peerDependencies||{}).filter(([n,r])=>n.startsWith('@wui-js/')&&!/^\^\d+\.\d+\.0$/.test(r)).forEach(([n,r])=>console.log('range:',n,r))"

# §7.2 — no changelog entry for the current version
v=$(cat {scope}/VERSION); grep -q "^## \[v$v\]" {scope}/docs/CHANGELOG-en.md || echo "no entry for v$v"
```

## Manual review

- §3: each change of the release has the right level, and the version increments once at the highest level.
- §3: the release has at least one change to its own library.
- §5.1: every use of another WUIJS library has a peer dependency.
- §5.5: the dependency graph has no cycle.
- §5.6: the library was tested with the lowest version of each peer range.
- §6: each unit that extends a class of another library declares and checks `static requires`.
- §7.3: a MAJOR entry starts with `Breaking changes`, with a migration step for each item.
