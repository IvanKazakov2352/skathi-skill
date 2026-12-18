# IsolateOptions

Source: https://skathi.land/std/isolator-isolate-options/

- Kind: Type (skathi:isolator)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { IsolateOptions } from "skathi:isolator";

export interface IsolateOptions {
    level: IsolateLevel;
    name?: string;
    modules?: readonly string[];
    expose?: Readonly<Record<string, Readonly<Record<string, HostFunction>>>>;
    net?: NetGrant;
    storage?: StorageGrant;
    /** Select a named partition. Access to its cookies requires net.cookies "own". */
    partition?: string;
    fs?: FsGrant;
    limits?: IsolateLimits;
    resolve?: (specifier: string, referrer: string) => ModuleSource | null | Promise<ModuleSource | null>;
    /** Max only. The helper runs with JIT disabled by default. */
    jit?: boolean;
    /** Max only. Enabled when the host provides WebAssembly. */
    wasm?: boolean;
    /** Pools the isolate imports as `shared:<name>`. A pool is granted to one isolate, once. */
    shared?: Readonly<Record<string, SharedPool>>;
}
```
