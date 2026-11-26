# appLocale.define()

> Adds translated strings for one or more languages, merged into what was defined before.

Source: https://skathi.land/app-api/locale-define/

- Kind: Method (Locale)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appLocale.define(messages: Messages): void

type Messages = Readonly<Record<string, Readonly<Record<string, string>>>>; // { tag: { key: text } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `messages` | `Messages` | Language tags (`en`, `pt-BR`, `zh-Hant`) mapping keys to text. Text may hold `{name}` placeholders. |

Returns: `undefined`.

## Behavior

- Keys are merged per language: a key defined again replaces the old text, other keys stay.
- A tag defined here joins `appLocale.available` and can be chosen by the language negotiation.
- Keys starting with `sk.` replace the SDK's own text in that language, for example `"sk.consent.allow": "&Erlauben"` in German. `&` marks the access key in dialog buttons.
- Tags are matched case-insensitively and stored in canonical form.

## Examples

### Load catalogs shipped with the app

```ts
import type { Messages } from "@skathi-native/runtime";
import { appLocale } from "skathi:app";
import en from "./locales/en.json";
import fr from "./locales/fr.json";

appLocale.define({ en, fr } satisfies Messages);
```

### Reword the SDK's microphone prompt

The SDK keys and their placeholders are `sk.app.this_app`, `sk.consent.microphone.title` and `.body` (`{app}`), `sk.consent.camera.title` and `.body`, `sk.consent.allow`, `sk.consent.block`, and the `sk.crash.*` keys of the crash dialog.

```ts
import { appLocale } from "skathi:app";

appLocale.define({
  en: { "sk.consent.microphone.title": "Let {app} hear you in calls?" },
});
```

## Edge cases

- A tag that is not a BCP 47 language tag, or a value that is not an object of strings, throws a `TypeError`; nothing from that call is defined.

## Related

- [appLocale.t()](locale-t.md)
- [appLocale.resolved / available](locale-resolved.md)
- [appLocale](app-locale.md)
