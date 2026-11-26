# appLocale.resolved / available

> The language actually in use after negotiation, and every language there is text for.

Source: https://skathi.land/app-api/locale-resolved/

- Kind: Property (Locale)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
readonly appLocale.resolved: string
readonly appLocale.available: readonly string[]
```

## Behavior

- `available` is the SDK's built-in languages followed by the ones the app defined, without duplicates.
- `resolved` is the first preference (`language`, then `navigator.languages`) that matches an available language exactly or by a shorter form, else another variant of the same language (`pt-PT` gets `pt-BR`), else `en`.
- Chinese without a script is mapped first: `zh-TW`, `zh-HK` and `zh-MO` to `zh-Hant`, other `zh` to `zh-Hans`.
- Both are read fresh on each access.

## Examples

### Format dates in the app's language

```ts
import { appLocale } from "skathi:app";

export const formatDay = (date: Date) =>
  new Intl.DateTimeFormat(appLocale.resolved, { weekday: "long", day: "numeric", month: "long" }).format(date);
```

## Related

- [appLocale.language](locale-language.md)
- [appLocale.t()](locale-t.md)
- [appLocale.define()](locale-define.md)
