# diagnostics

> What an error reporter needs from the host: a durable outbox, host events for breadcrumbs, the device context, sessions and debug IDs.

Source: https://skathi.land/std/diagnostics/

- Kind: Object (skathi:diagnostics)
- Status in Skathi: Supported since 0.12.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.12: Arrived in 0.12.0.
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/diagnostics.rs)

## Syntax

```ts
import { diagnostics } from "skathi:diagnostics";

/** False in `sk dev` and debug hosts, unless `SK_DIAGNOSTICS=1` is set. Off, the outbox takes
nothing and host events still arrive. */
readonly diagnostics.enabled: boolean
/** The user's answer, kept across launches; true until `setConsent(false)`. */
readonly diagnostics.consent: boolean
/** False drops what the outbox holds and takes nothing more until true. */
diagnostics.setConsent(consent: boolean): void
/** `{ "sk://app.prod.js": "<uuid>" }`, the IDs `sk publish` writes into `symbols/`; empty without a package. */
diagnostics.debugIds(): Record<string, string>
/** While the app's code runs from its native image, its frames name the image's input script; this
says where those lines are in `sk://app.prod.js`. Empty under the JIT. */
diagnostics.sourceSections(): SourceSection[]
diagnostics.context(): DiagnosticsContext
/** This launch's session, and the last run that is over (an abnormal one first); a run still open
in another instance is never `previous`. Each run is `previous` once; `null` when there is none. */
diagnostics.session(): { current: Session; previous: PreviousSession | null; }
/** Keeps `data` (JSON) with this launch's session, for the next launch to read. */
diagnostics.updateSession(data: unknown): void
/** Calls `listener` with each host event, in order, from the next turn on; returns the unsubscribe. */
diagnostics.onHostEvent(listener: (event: HostEvent) => void): () => void
readonly diagnostics.outbox: Outbox
```

## Behavior

- The module names no vendor. [`@skathi-native/sentry`](../guides/sentry.md) is built on it; a reporter for another backend, or your own collector, uses the same calls.
- Diagnostics are off under `sk dev` and in debug hosts, unless the environment variable `SK_DIAGNOSTICS=1` is set. Off, [`diagnostics.enabled`](diagnostics.md) is `false`, the outbox takes nothing and host events still arrive.
- The host starts on the app's first call into the module: the session, the outbox's sender and the host events begin there. An app that never uses `diagnostics` gets no session files, sender thread or hooks.
- `consent` is the user's answer, kept across launches and shared with other instances of the app running at the same time. It is `true` until [`setConsent(false)`](diagnostics-set-consent.md).
- [`outbox`](diagnostics-outbox-enqueue.md) sends what you give it from a host thread, so a report survives being offline and the app closing. [`onHostEvent()`](diagnostics-on-host-event.md) reports console lines, requests, window changes and the outbox's answers. [`context()`](diagnostics-context.md) describes the machine and the app. [`session()`](diagnostics-session.md) says how the last launch ended.
- [`debugIds()`](diagnostics-debug-ids.md) and [`sourceSections()`](diagnostics-source-sections.md) let a reporter match stack frames to the source maps `sk publish` writes to `.sk/symbols` in the release folder.

## Examples

### Send a crash note to your own server

```ts
import { diagnostics } from "skathi:diagnostics";

addEventListener("error", (event) => {
  const { app, os, runtime } = diagnostics.context();
  diagnostics.outbox.enqueue({
    url: "https://reports.example.com/errors",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ message: event.message, app: app.version, os: os.name, skathi: runtime.version }),
    category: "error",
  });
});
```

## Related

- [diagnostics.outbox.enqueue()](diagnostics-outbox-enqueue.md)
- [diagnostics.onHostEvent()](diagnostics-on-host-event.md)
- [diagnostics.context()](diagnostics-context.md)
- [diagnostics.session()](diagnostics-session.md)
- [diagnostics.setConsent()](diagnostics-set-consent.md)
