# Lang es

Rules for Spanish text addressed to the end user, in any layer: UI language files, backend texts of transactional
emails, and any other user-facing message.

## 1. Informal register (tú), never formal (usted)

Every text that addresses the user directly uses the informal second person ("tú"), never the formal form ("usted").
This covers:

- Imperative verbs: `revisa` (not `revise`), `asegúrate` (not `asegúrese`), `vuelve` (not `vuelva`), `confirma` (not
  `confirme`).
- Pronouns and possessives addressed to the user: `tú`, `tu`, `tus` (not `usted`, `su`, `sus`).
- Confirmation questions: `¿Confirmas...?` (not `¿Confirma...?`).

```
// incorrect
"Asegúrese que el dispositivo cuenta con conexión a Internet."
"Por favor revise las credenciales de acceso."
"¿Confirma que desea salir de la sesión?"

// correct
"Asegúrate que el dispositivo cuenta con conexión a Internet."
"Por favor revisa las credenciales de acceso."
"¿Confirmas que deseas salir de la sesión?"
```

---

## 2. Direct address in descriptive rules

Texts that describe the requirement of a field (password, image, nickname) are written as a direct instruction to the
user, not as an impersonal third-person description of the object, even when the latter is grammatically correct.

```
// incorrect: describes the object in the third person
"La contraseña debe tener a lo menos 8 caracteres, contener a lo menos un número, una mayúscula y una minúscula."

// correct: direct instruction in the second person
"Debes crear una contraseña de al menos 8 caracteres, con al menos un número, una mayúscula y una minúscula."
```

---

## 3. Consent and notification names: purpose over channel

Boolean fields that control communications sent to the user (columns, configuration keys, environment variables) are
named after the **purpose** of the content, not the **delivery channel**.

- The channel (email, push, SMS) is incidental and may change without changing the purpose of the consent.
- Consent regulations (GDPR, CCPA) require explicit opt-in by *purpose* (for example, marketing), not by channel.
- The channel name (`mail`, `email`) is reserved for cases where the channel itself is what matters: typically
  informational or security notifications that need no opt-in.

```
// incorrect: names the channel when the purpose is what matters
emailOptIn           // ambiguous: does it cover every email, security emails included?

// correct: names the purpose
marketingOptIn       // explicit consent for marketing emails

// correct: the channel matters (security notification, not an opt-in)
mailAuthNotification // access notification by email, informational, needs no consent
```

---

## Verification

```bash
# §1 — formal register (review each hit: "su"/"sus" may refer to a third party)
grep -rniE "(^|[^[:alnum:]_])(usted|asegúrese|revise|confirme|vuelva|ingrese|desea|¿confirma)([^[:alnum:]_]|$)" {scope}
```

## Manual review

- §1: possessives and pronouns in context.
- §2: each descriptive text of a field rule is a direct instruction ("Debes..."), not an impersonal description.
- §3: names of consent and notification fields.
