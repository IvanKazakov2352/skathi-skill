# SerialError

> Rejects with an `Error` whose `code` says what happened: `"EFORBIDDEN"` (no rule of
"permissions.serial" names the port, or it is not a serial port), `"ENOENT"`, `"EBUSY"`, `"EACCES"`,
`"EINVAL"`, `"ENOTSUP"`, `"EMFILE"`, `"ENODEV"` (unplugged), `"ETIMEDOUT"`, `"ELOCKED"`, `"EIO"` (a
call after `close()`). `osError` is the system's number and `path` the port.

Source: https://skathi.land/std/serial-serial-error/

- Kind: Type (skathi:serial)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { SerialError } from "skathi:serial";

export interface SerialError extends Error {
    readonly code: string;
    readonly osError?: number;
    readonly path?: string;
}
```
