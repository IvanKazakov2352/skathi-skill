# HidError

> Rejects with an `Error` whose `code` says what happened: `"EFORBIDDEN"` (no rule of
"permissions.hid" names the device or the report), `"ENOENT"`, `"EBUSY"` (this app has it open),
`"EACCES"` (the system does not let this user open it), `"EINVAL"`, `"ENOTSUP"`, `"EMFILE"`,
`"ENODEV"` (unplugged), `"ETIMEDOUT"`, `"EIO"` (a call after `close()`).

Source: https://skathi.land/std/hid-hid-error/

- Kind: Type (skathi:hid)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { HidError } from "skathi:hid";

export interface HidError extends Error {
    readonly code: string;
    readonly osError?: number;
}
```
