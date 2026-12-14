# diagnostics.onHostEvent()

> Calls a listener with each event the host reports: console lines, requests, window changes and outbox answers.

Source: https://skathi.land/std/diagnostics-on-host-event/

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

diagnostics.onHostEvent(listener: (event: HostEvent) => void): () => void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `listener` | `(event: HostEvent) => void` | Called with each event, in order, from the next turn on. |

Returns: A function that removes the listener.

## Behavior

- `"console"`: a line the console printed, with its `level` and the `message` as printed, the user's home folder in it as `~`.
- `"http"`: a `fetch` or XHR request (`api`), with `method`, `url` without the query, the fragment or a `user:password@` and with the user's home folder as `~`, `status` (0 when there was no response) and `duration` in milliseconds.
- `"app.lifecycle"`: a window opened, gained or lost focus, was minimized or restored, or a pop-out closed. `window` is `"main"` for the primary window, else the pop-out's id.
- `"outbox"`: the answer to one send from the outbox, with the entry's `category`, the `status` (0 when there was no response) and the response `headers`, with lower-case names.
- Every event has a `timestamp` in milliseconds since the epoch. The host reports these itself, so a reporter never wraps `console`, `fetch` or `addEventListener`.

## Examples

### Keep the last console lines for a bug report

```ts
import { diagnostics } from "skathi:diagnostics";

const recent: string[] = [];
diagnostics.onHostEvent((event) => {
  if (event.type !== "console") return;
  recent.push(`[${event.level}] ${event.message}`);
  if (recent.length > 50) recent.shift();
});
```

## Related

- [diagnostics](diagnostics.md)
- [diagnostics.outbox.hold()](diagnostics-outbox-hold.md)
