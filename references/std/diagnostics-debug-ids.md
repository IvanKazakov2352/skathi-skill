# diagnostics.debugIds()

> The debug ID of each of the app's scripts, as `sk publish` wrote them into `symbols/`.

Source: https://skathi.land/std/diagnostics-debug-ids/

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

diagnostics.debugIds(): Record<string, string>
```

Returns: `{ "sk://app.prod.js": "<uuid>" }`: the URL the script runs under, as stack frames name it, and its debug ID. Empty without a package, as under `sk dev`.

## Behavior

- `sk publish` writes the bundle, its source map with the same debug ID and a `manifest.json` to `.sk/symbols` in the release folder (`dist/release/.sk/symbols` by default). None of it ships; the manifest also has the `build` that [`context()`](diagnostics-context.md) reports. A reporter sends the IDs with each error so its backend picks the right source map.

## Examples

### Attach the debug IDs to a report

```ts
import { diagnostics } from "skathi:diagnostics";

export const images = Object.entries(diagnostics.debugIds()).map(([url, id]) => ({ url, id }));
```

## Related

- [diagnostics.sourceSections()](diagnostics-source-sections.md)
- [diagnostics](diagnostics.md)
