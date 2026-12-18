# IsolateCookies

Source: https://skathi.land/std/isolator-isolate-cookies/

- Kind: Type (skathi:isolator)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/isolator/cookies.rs)

## Syntax

```ts
import type { IsolateCookies } from "skathi:isolator";

export interface IsolateCookies {
    get(url: string, name: string): IsolateCookie | null;
    getAll(url: string): IsolateCookie[];
    set(cookie: IsolateCookieInit): void;
    delete(url: string, name: string): number;
    clear(): void;
}
```
