# diagnostics.updateSession()

> Keeps JSON data with this launch's session, for the next launch to read.

Source: https://skathi.land/std/diagnostics-update-session/

- Kind: Function (skathi:diagnostics)
- Status in Skathi: Supported since 0.12.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.12: Arrived in 0.12.0.
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/diagnostics.rs)

## Syntax

```ts
import { diagnostics } from "skathi:diagnostics";

diagnostics.updateSession(data: unknown): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `data` | `unknown` | A JSON value; it replaces what was kept before. |

Returns: Nothing.

## Behavior

- The next launch reads it as `previous.data` from [`session()`](diagnostics-session.md), whether this launch closes cleanly or not.

## Examples

### Remember the open document

```ts
import { diagnostics } from "skathi:diagnostics";

export function documentOpened(path: string): void {
  diagnostics.updateSession({ document: path });
}
```

## Related

- [diagnostics.session()](diagnostics-session.md)
