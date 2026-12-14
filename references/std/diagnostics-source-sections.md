# diagnostics.sourceSections()

> Where the frames of an app compiled ahead of time sit in `sk://app.prod.js`.

Source: https://skathi.land/std/diagnostics-source-sections/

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

diagnostics.sourceSections(): SourceSection[]
```

Returns: A list of sections, empty under the JIT. Lines `firstLine` to `lastLine` of the script the engine calls `url` are `target`'s, moved down by `lineOffset`: a frame at `url:line:column` in that range is `target:(line - lineOffset):column`.

## Behavior

- While the app's code runs from its [native image](../guides/aot.md), stack frames name the image's input script instead of `sk://app.prod.js`. Map them back before matching them to the source map.

## Examples

### Map a frame back to the bundle

```ts
import { diagnostics } from "skathi:diagnostics";

export function toBundle(url: string, line: number): { url: string; line: number } {
  for (const s of diagnostics.sourceSections())
    if (s.url === url && line >= s.firstLine && line <= s.lastLine) return { url: s.target, line: line - s.lineOffset };
  return { url, line };
}
```

## Related

- [diagnostics.debugIds()](diagnostics-debug-ids.md)
- [Runtime.isAot()](runtime-is-aot.md)
