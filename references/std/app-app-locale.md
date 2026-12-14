# AppLocale

Source: https://skathi.land/std/app-app-locale/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { AppLocale } from "skathi:app";

export interface AppLocale {
    /** The language the SDK's dialogs and `t` use: `language` if set, else the best match for `navigator.languages`. */
    readonly resolved: string;
    /** `null` follows `navigator.languages`. */
    language: string | null;
    readonly available: readonly string[];
    /** `{ "de": { "app.hello": "Hallo {name}" } }`; `sk.*` keys reword or translate the SDK's own text. */
    define(messages: Messages): void;
    t(key: string, args?: MessageArgs): string;
}
```
