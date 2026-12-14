# diagnostics.outbox.enqueue()

> Writes a request to the outbox on disk; a host thread sends it until the server answers.

Source: https://skathi.land/std/diagnostics-outbox-enqueue/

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

diagnostics.outbox.enqueue(entry: OutboxEntry): boolean
```

| Parameter | Type | Description |
| --- | --- | --- |
| `entry.url` | `string` | Where the request goes. |
| `entry.headers` (optional) | `Record<string, string>` | Request headers. |
| `entry.body` | `string \| ArrayBuffer \| ArrayBufferView` | The request body, sent as it is. |
| `entry.category` | `string` | What [`outbox.hold()`](diagnostics-outbox-hold.md) holds the entry by. Letters, digits, `-` and `_`, at most 32. |
| `entry.rewriteSentAt` (optional) | `boolean` | When the body's first line is a JSON object with `sent_at`, the host sets it to the time of each send, as an RFC 3339 UTC string. |

Returns: `true` when the entry was written; `false` when diagnostics are off or the user said no, and nothing is written.

## Behavior

- Entries are sent oldest first, from a host thread. The entry stays on disk until the server answers it, so it outlives a lost connection and the app closing.
- The host does not read the body. Each send's answer comes back as an `outbox` event to [`onHostEvent()`](diagnostics-on-host-event.md).
- Diagnostics are off under `sk dev` and in debug hosts, unless the environment variable `SK_DIAGNOSTICS=1` is set. Off, [`diagnostics.enabled`](diagnostics.md) is `false`, the outbox takes nothing and host events still arrive.

## Examples

### Queue a JSON report

```ts
import { diagnostics } from "skathi:diagnostics";

const queued = diagnostics.outbox.enqueue({
  url: "https://reports.example.com/events",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ kind: "export-failed", at: Date.now() }),
  category: "event",
});
```

## Related

- [diagnostics.outbox.hold()](diagnostics-outbox-hold.md)
- [diagnostics.outbox.flush()](diagnostics-outbox-flush.md)
- [diagnostics.onHostEvent()](diagnostics-on-host-event.md)
