# appLocale.t()

> Returns the text of a key in the resolved language, with `{name}` placeholders filled in.

Source: https://skathi.land/app-api/locale-t/

- Kind: Method (Locale)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appLocale.t(key: string, args?: MessageArgs): string

type MessageArgs = Readonly<Record<string, string | number>>;
```

| Parameter | Type | Description |
| --- | --- | --- |
| `key` | `string` | A key given to `define()`, or an `sk.*` key. |
| `args` (optional) | `MessageArgs` | Values for the placeholders; numbers are turned into text. |

Returns: The text. A key found nowhere returns the key itself.

## Behavior

- Lookup: the resolved language, then shorter forms of it (`de-AT`, then `de`), then `en`. At each step the app's catalog comes before the SDK's.
- `{name}` is replaced by `args.name`. A placeholder without a matching argument is left as written.
- There are no plural rules or number formatting; choose the key in code, and format with `Intl` before passing the value.

## Examples

### Plural by key

```ts
import { appLocale } from "skathi:app";

export function unread(count: number): string {
  const key = count === 1 ? "inbox.unread.one" : "inbox.unread.other";
  return appLocale.t(key, { count: count.toLocaleString(appLocale.resolved) });
}
```

## Edge cases

- A language picked from the SDK's own list may have no catalog of the app's: then `t` falls back to the app's `en` text, while the SDK's dialogs are still translated.

## Related

- [appLocale.define()](locale-define.md)
- [appLocale.resolved / available](locale-resolved.md)
