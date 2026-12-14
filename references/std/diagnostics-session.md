# diagnostics.session()

> This launch's session, and whether the launch before it closed cleanly.

Source: https://skathi.land/std/diagnostics-session/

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

diagnostics.session(): { current: Session; previous: PreviousSession | null; }
```

Returns: `{ current, previous }`. `current` has a random UUID `id`, new each launch, `started` in milliseconds since the epoch, and the `data` last passed to [`updateSession()`](diagnostics-update-session.md), `null` before. `previous` is the same for the launch before, with `status` and `ended`, or `null` on the first launch.

## Behavior

- `previous.status` is `"exited"` when that launch closed cleanly and `"abnormal"` when it ended any other way: a crash, a kill, a power loss. `ended` is when it closed, `null` for an abnormal end.
- A launch still running in another instance of the app is never `previous`, and each launch is `previous` once. When several ended since, `previous` is the latest abnormal one, else the latest.

## Examples

### Offer to restore work after a crash

```ts
import { diagnostics } from "skathi:diagnostics";

const { previous } = diagnostics.session();
export const offerRestore = previous?.status === "abnormal";
```

## Related

- [diagnostics.updateSession()](diagnostics-update-session.md)
- [diagnostics](diagnostics.md)
