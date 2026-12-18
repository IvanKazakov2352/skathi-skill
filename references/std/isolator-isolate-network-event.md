# IsolateNetworkEvent

Source: https://skathi.land/std/isolator-isolate-network-event/

- Kind: Type (skathi:isolator)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { IsolateNetworkEvent } from "skathi:isolator";

export type IsolateNetworkEvent = Event & ({
    readonly kind: "address-refused";
    readonly host: string;
    readonly address: string;
    readonly port: number;
} | {
    readonly kind: "certificate-refused";
    readonly origin: string;
    readonly fingerprint: string;
} | {
    readonly kind: "reports-dropped";
    readonly count: number;
});
```
