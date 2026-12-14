# UsbError

> Rejects with an `Error` whose `code` says what happened: `"EFORBIDDEN"`, `"ENOENT"`, `"EBUSY"`,
`"EACCES"` (on Linux, a udev rule is missing), `"EINVAL"`, `"ENOTSUP"`, `"EMFILE"`, `"ENODEV"`
(unplugged), `"ETIMEDOUT"`, `"ECANCELED"`, `"EPIPE"` (the endpoint stalled), `"EIO"`.

Source: https://skathi.land/std/usb-usb-error/

- Kind: Type (skathi:usb)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { UsbError } from "skathi:usb";

export interface UsbError extends Error {
    readonly code: string;
    readonly osError?: number;
}
```
