# UsbEndpoint

Source: https://skathi.land/std/usb-usb-endpoint/

- Kind: Type (skathi:usb)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { UsbEndpoint } from "skathi:usb";

export interface UsbEndpoint {
    /** 1 to 15: what `transferIn()` and `transferOut()` take. */
    readonly endpointNumber: number;
    readonly direction: "in" | "out";
    readonly type: "bulk" | "interrupt" | "isochronous";
    readonly packetSize: number;
}
```
