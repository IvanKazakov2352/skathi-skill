# SkLaunchEvent

Source: https://skathi.land/std/app-sk-launch-event/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { SkLaunchEvent } from "skathi:app";

export interface SkLaunchEvent extends Event {
    readonly argv: readonly string[];
    readonly cwd: string;
    readonly url: string | null;
    readonly paths: readonly string[];
    /** `"open-url"` for a link to a registered scheme, `"open-file"` for files the system opened the running app with (macOS), else `"second-instance"`. */
    readonly source: "second-instance" | "open-url" | "open-file";
}
```
