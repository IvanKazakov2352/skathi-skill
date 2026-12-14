# DevtoolsInfo

Source: https://skathi.land/std/app-devtools-info/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { DevtoolsInfo } from "skathi:app";

export interface DevtoolsInfo {
    enabled: boolean;
    locked: boolean;
    port: number | null;
    pid: number;
    key: boolean;
    inspectors: number;
    /** The dist slot whose `devtools.json` this host publishes into. */
    slot: string;
}
```
