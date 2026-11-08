# Lang es

Reglas para el texto en español dirigido al usuario final, en cualquier capa: archivos de idioma de la UI, textos de
backend de los correos transaccionales y cualquier otro mensaje visible para el usuario.

> Traducción de lectura. El texto normativo es `src/wui-js/specs/content/lang-es-0.1.md`.

## 1. Registro informal (tú), nunca formal (usted)

Todo texto que se dirige directamente al usuario usa la segunda persona informal ("tú"), nunca la forma formal
("usted"). Esto cubre:

- Verbos en imperativo: `revisa` (no `revise`), `asegúrate` (no `asegúrese`), `vuelve` (no `vuelva`), `confirma` (no
  `confirme`).
- Pronombres y posesivos dirigidos al usuario: `tú`, `tu`, `tus` (no `usted`, `su`, `sus`).
- Preguntas de confirmación: `¿Confirmas...?` (no `¿Confirma...?`).

```
// incorrecto
"Asegúrese que el dispositivo cuenta con conexión a Internet."
"Por favor revise las credenciales de acceso."
"¿Confirma que desea salir de la sesión?"

// correcto
"Asegúrate que el dispositivo cuenta con conexión a Internet."
"Por favor revisa las credenciales de acceso."
"¿Confirmas que deseas salir de la sesión?"
```

---

## 2. Dirección directa en reglas descriptivas

Los textos que describen el requisito de un campo (contraseña, imagen, apodo) se escriben como una instrucción directa
al usuario, no como una descripción impersonal en tercera persona del objeto, aunque esta última sea gramaticalmente
correcta.

```
// incorrecto: describe el objeto en tercera persona
"La contraseña debe tener a lo menos 8 caracteres, contener a lo menos un número, una mayúscula y una minúscula."

// correcto: instrucción directa en segunda persona
"Debes crear una contraseña de al menos 8 caracteres, con al menos un número, una mayúscula y una minúscula."
```

---

## 3. Nombres de consentimiento y notificación: propósito sobre canal

Los campos booleanos que controlan comunicaciones enviadas al usuario (columnas, claves de configuración, variables de
entorno) se nombran por el **propósito** del contenido, no por el **canal de entrega**.

- El canal (email, push, SMS) es incidental y puede cambiar sin cambiar el propósito del consentimiento.
- Las regulaciones de consentimiento (GDPR, CCPA) exigen opt-in explícito por *propósito* (por ejemplo, marketing), no
  por canal.
- El nombre del canal (`mail`, `email`) se reserva para los casos en que el canal mismo es lo que importa: típicamente
  notificaciones informativas o de seguridad que no requieren opt-in.

```
// incorrecto: nombra el canal cuando lo que importa es el propósito
emailOptIn           // ambiguo: ¿cubre todos los correos, incluidos los de seguridad?

// correcto: nombra el propósito
marketingOptIn       // consentimiento explícito para correos de marketing

// correcto: el canal importa (notificación de seguridad, no un opt-in)
mailAuthNotification // notificación de acceso por correo, informativa, no necesita consentimiento
```

---

## Verificación

```bash
# §1 — registro formal (revisa cada resultado: "su"/"sus" pueden referirse a un tercero)
grep -rniE "(^|[^[:alnum:]_])(usted|asegúrese|revise|confirme|vuelva|ingrese|desea|¿confirma)([^[:alnum:]_]|$)" {scope}
```

## Revisión manual

- §1: posesivos y pronombres en contexto.
- §2: cada texto descriptivo de una regla de campo es una instrucción directa ("Debes..."), no una descripción
  impersonal.
- §3: nombres de campos de consentimiento y notificación.
