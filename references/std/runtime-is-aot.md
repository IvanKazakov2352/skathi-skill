# Runtime.isAot()

> Tells whether the app's code is running from its native image.

Source: https://skathi.land/std/runtime-is-aot/

- Kind: Function (skathi:runtime)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `gc` collects and measures the worker's own heap, and its `pressure` event fires as on the page. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/runtime.rs)

## Syntax

```ts
import { Runtime } from "skathi:runtime";

Runtime.isAot(): boolean
```

Returns: `true` while the app's code runs from its [native image](../guides/aot.md), else `false`.

## Behavior

- The result is available as soon as the entry module starts, before the app mounts or awaits a promise.
- It is `false` under `sk dev`, in a build without `--aot`, and with the environment variable `SK_APP_ENGINE=jit`.
- It is `false` after a reload, which runs the bundle. The native entry runs once per process.
- The `native-aot` name in [`runtime.features`](runtime.md) says the host can load a native image. `isAot()` says the app is running from one now.

## Examples

### Log how the app's code runs

```ts
import { Runtime } from "skathi:runtime";

console.info(Runtime.isAot() ? "Running from the native image" : "Running the bundle");
```

## Related

- [runtime](runtime.md)
- [Runtime.isSingleFile()](runtime-is-single-file.md)
