# diagnostics.setConsent()

> Records whether the user agrees to send reports; the host keeps the answer across launches.

Source: https://skathi.land/std/diagnostics-set-consent/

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

diagnostics.setConsent(consent: boolean): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `consent` | `boolean` | The user's answer. |

Returns: Nothing.

## Behavior

- `false` drops what the outbox holds, and [`outbox.enqueue()`](diagnostics-outbox-enqueue.md) takes nothing more until `setConsent(true)`. `diagnostics.consent` reads the answer.

## Examples

### Ask once

```ts
import { diagnostics } from "skathi:diagnostics";

declare function askToSendReports(): Promise<boolean>;

if (diagnostics.consent) diagnostics.setConsent(await askToSendReports());
```

## Related

- [diagnostics](diagnostics.md)
- [diagnostics.outbox.enqueue()](diagnostics-outbox-enqueue.md)
