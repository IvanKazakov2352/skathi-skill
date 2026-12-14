# AppHost

Source: https://skathi.land/std/app-app-host/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { AppHost } from "skathi:app";

export interface AppHost {
    readonly available: boolean;
    readonly functions: readonly string[];
    call<T = unknown>(name: string, ...args: unknown[]): Promise<T>;
    on(event: string, handler: (data: unknown) => void): () => void;
    off(event: string, handler: (data: unknown) => void): void;
}
```
