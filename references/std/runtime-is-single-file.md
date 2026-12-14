# Runtime.isSingleFile()

> Tells whether the app needs no file beside its executable.

Source: https://skathi.land/std/runtime-is-single-file/

- Kind: Function (skathi:runtime)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `gc` collects and measures the worker's own heap, and its `pressure` event fires as on the page. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/runtime.rs)

## Syntax

```ts
import { Runtime } from "skathi:runtime";

Runtime.isSingleFile(): boolean
```

Returns: `true` when the payload is inside the executable and there are no asset packs, no `icu.skpk` and no native image file to load.

## Behavior

- A macOS `.app` bundle counts as one file.
- It is `false` under `sk dev` and for a payload read from a file.

## Examples

### Choose how to update the app

```ts
import { Runtime } from "skathi:runtime";

export function updateStrategy(): "replace-executable" | "replace-folder" {
  return Runtime.isSingleFile() ? "replace-executable" : "replace-folder";
}
```

## Related

- [runtime](runtime.md)
- [Runtime.isAot()](runtime-is-aot.md)
- [app.restart()](app-restart.md)
