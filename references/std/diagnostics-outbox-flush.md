# diagnostics.outbox.flush()

> Waits until the outbox has sent everything it can send now.

Source: https://skathi.land/std/diagnostics-outbox-flush/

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

diagnostics.outbox.flush(timeout?: number): Promise<boolean>
```

| Parameter | Type | Description |
| --- | --- | --- |
| `timeout` (optional) | `number` | Milliseconds to wait at most. Default: `2000`. |

Returns: A promise of `true` when nothing sendable is left, or `false` when the timeout passed first.

## Behavior

- Entries waiting out a failed send's backoff or a [`hold()`](diagnostics-outbox-hold.md) are not sendable now: `flush()` does not wait for them.

## Examples

### Send before a restart

```ts
import { app } from "skathi:app";
import { diagnostics } from "skathi:diagnostics";

await diagnostics.outbox.flush(1000);
app.restart();
```

## Related

- [diagnostics.outbox.enqueue()](diagnostics-outbox-enqueue.md)
