[English](https://github.com/wui-js/wuijs-specs-lib/blob/main/docs/README-en.md) |
[Español](https://github.com/wui-js/wuijs-specs-lib/blob/main/docs/README-es.md)
---

# wuijs-specs-lib

|                       | |
| --------------------- | --- |
| **Nombre librería**   | `wuijs-specs-lib` |
| **Versión librería**  | `0.4.0` ([Registro de Cambios](https://github.com/wui-js/wuijs-specs-lib/blob/main/docs/CHANGELOG-es.md)) |
| **Versión documento** | `0.4.0.20261208.0` |
| **Licencia**          | `Licencia Apache 2.0` |
| **Autor**             | `Sergio E. Belmar V. <wuijs.project@gmail.com>` |
| **Repositorio**       | [https://github.com/wui-js/wuijs-specs-lib](https://github.com/wui-js/wuijs-specs-lib) |
| **Documentación**     | [https://docs.wuijs.dev](https://docs.wuijs.dev) |
| **Sitio web**         | [https://wuijs.dev](https://wuijs.dev) |

## Índice

*   [Descripción General](#overview)
	*   [Acerca del Proyecto WUI/JS](#project)
	*   [Tabla de Especificaciones](#spectable)
	*   [Mapa de Directorios](#dirmap)
*   [Uso](#usage)

<a name="overview"></a>

## Descripción General

WUI/JS Specs Lib es una librería versionada de especificaciones universales de código, contenido y publicación, compartidas por todos los proyectos WUI/JS. Las librerías y aplicaciones adoptan una versión concreta de cada especificación.

<a name="project"></a>

### Acerca del Proyecto WUI/JS

WUI/JS Specs Lib es parte del proyecto WUI/JS, que consta actualmente de 8 repositorios:

-	[https://github.com/wui-js/wuijs-main-lib](https://github.com/wui-js/wuijs-main-lib)<br>
	Librería Principal UI.<br><br>
-	[https://github.com/wui-js/wuijs-data-lib](https://github.com/wui-js/wuijs-data-lib)<br>
	Librería de Datos de referencia.<br><br>
-	[https://github.com/wui-js/wuijs-plugins-lib](https://github.com/wui-js/wuijs-plugins-lib)<br>
	Librería de Complementos UI.<br><br>
-	[https://github.com/wui-js/wuijs-views-lib](https://github.com/wui-js/wuijs-views-lib)<br>
	Librería de Vistas UI.<br><br>
-	[https://github.com/wui-js/wuijs-environment-lib](https://github.com/wui-js/wuijs-environment-lib)<br>
	Librería Puente UI entre entornos web y motores de renderizado web nativos.<br><br>
-	[https://github.com/wui-js/wuijs-lab-lib](https://github.com/wui-js/wuijs-lab-lib)<br>
	Librería de componentes UI experimentales.<br><br>
-	[https://github.com/wui-js/wuijs-specs-lib](https://github.com/wui-js/wuijs-specs-lib)<br>
	Librería de Especificaciones universales de código y contenido.<br><br>
-	[https://github.com/wui-js/wuijs-demos](https://github.com/wui-js/wuijs-demos)<br>
	Repositorio con demos y ejemplos de uso de las librerías del proyecto.<br><br>

<a name="spectable"></a>

### Tabla de Especificaciones

| Especificación                 | Versión | Alcance                                                                                     |
| ------------------------------ |:-------:| ------------------------------------------------------------------------------------------- |
| `specs-0.3.md`                 | `0.3`  | Cómo se nombran, organizan, versionan, adoptan y aplican las specs.                         |
| `coding/css-0.2.md`            | `0.2`  | Reglas generales para todo archivo `.css`.                                                  |
| `coding/css-components-0.2.md` | `0.2`  | Hojas de estilo de clases de componente (`.css`, `.root.css`, hojas complementarias).       |
| `coding/go-0.1.md`             | `0.1`  | Reglas generales para todo archivo `.go`.                                                   |
| `coding/html-0.1.md`           | `0.1`  | Documentos HTML (`.html`) y fragmentos (`.htm`).                                            |
| `coding/java-0.2.md`           | `0.2`  | Reglas generales para archivos fuente Java (`.java`).                                       |
| `coding/js-0.2.md`             | `0.2`  | Reglas generales para todo archivo `.js`.                                                   |
| `coding/js-components-0.2.md`  | `0.2`  | Clases de componente de una librería WUIJS (`{prefix}-{component}-{version}.js`).           |
| `coding/js-fragments-0.3.md`   | `0.3`  | Clases de fragmento: el `.js` de cada trío `.htm`/`.css`/`.js` que compone una página.      |
| `coding/js-languages-0.2.md`   | `0.2`  | Archivos de idioma que carga `WUILanguage` (modos `.js` y `.json`).                         |
| `coding/js-pages-0.3.md`       | `0.3`  | Clases de página: el `.js` de cada página HTML que compone fragmentos.                      |
| `coding/json-0.1.md`           | `0.1`  | Archivos JSON escritos a mano: configuraciones, registros, traducciones y fuentes de datos. |
| `coding/md-0.1.md`             | `0.1`  | Reglas generales para los documentos `.md`.                                                 |
| `coding/py-0.1.md`             | `0.1`  | Reglas generales para todo archivo `.py`.                                                   |
| `coding/sh-0.2.md`             | `0.2`  | Scripts de shell (`.sh`), ejecutables y archivos de librería.                               |
| `coding/sql-0.1.md`            | `0.1`  | Archivos SQL (`.sql`): consultas, scripts de instalación y migraciones.                     |
| `coding/swift-0.2.md`          | `0.2`  | Reglas generales para archivos fuente Swift (`.swift`).                                     |
| `content/lang-es-0.1.md`       | `0.1`  | Texto en español dirigido al usuario final, en cualquier capa.                              |
| `release/versioning-0.1.md`    | `0.1`  | Versiones de librería y de unidad, contrato público y dependencias entre librerías.         |

<a name="dirmap"></a>

### Mapa de Directorios

```bash
wuijs-specs-lib/
├── docs/
│   └── specs/                          # Traducción al español, mismo árbol que src, sin versión y con sufijo -es
├── legacy/
│   └── wui-js/
│       └── specs/                      # Versiones anteriores
└── src/
    └── wui-js/
        └── specs/                      # Fuente de verdad, en inglés
            ├── specs-{v}.md
            ├── coding/
            │   ├── {lenguaje}-{v}.md
            │   └── {lenguaje}-{uso}-{v}.md
            ├── content/
            │   └── lang-{idioma}-{v}.md
            └── release/
                └── {tema}-{v}.md
```

<a name="usage"></a>

## Uso

Cada proyecto referencia la versión de la especificación que adopta (por ejemplo `coding/js-components-0.2.md`) y ejecuta los comandos de su sección Verificación sobre su propio alcance (`{scope}`).
