# diagnostics.outbox.hold()

> Sends nothing of a category until a given time, as a server's rate limit asks.

Source: https://skathi.land/std/diagnostics-outbox-hold/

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

diagnostics.outbox.hold(category: string, until: number): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `category` | `string` | The `category` the entries were enqueued with. |
| `until` | `number` | Milliseconds since the epoch. |

Returns: Nothing.

## Behavior

- Entries of the category stay in the outbox and go out after `until`. Other categories are sent as usual.
- Read the limit from the `headers` of an `outbox` host event, in whatever form your server gives it.

## Examples

### Honour Retry-After

```ts
import { diagnostics } from "skathi:diagnostics";

diagnostics.onHostEvent((event) => {
  if (event.type !== "outbox" || event.status !== 429) return;
  const seconds = Number(event.headers["retry-after"] ?? 60);
  diagnostics.outbox.hold(event.category, Date.now() + seconds * 1000);
});
```

## Related

- [diagnostics.outbox.enqueue()](diagnostics-outbox-enqueue.md)
- [diagnostics.onHostEvent()](diagnostics-on-host-event.md)
