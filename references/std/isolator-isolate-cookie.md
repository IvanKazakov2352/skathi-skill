# IsolateCookie

Source: https://skathi.land/std/isolator-isolate-cookie/

- Kind: Type (skathi:isolator)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { IsolateCookie } from "skathi:isolator";

export interface IsolateCookie {
    name: string;
    value: string;
    domain: string;
    path: string;
    hostOnly: boolean;
    secure: boolean;
    httpOnly: boolean;
    sameSite: "" | "Strict" | "Lax" | "None";
    /** Unix milliseconds, or null for a session cookie. */
    expires: number | null;
}
```
