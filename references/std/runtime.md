# runtime

> The Skathi version of the host and the optional parts it was built with.

Source: https://skathi.land/std/runtime/

- Kind: Object (skathi:runtime)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.

## Syntax

```ts
import { Runtime, runtime } from "skathi:runtime";

readonly runtime.version: string
readonly runtime.features: ReadonlySet<string>

Runtime.isAot(): boolean
Runtime.isSingleFile(): boolean
```

## Behavior

- `runtime.version` is the version of Skathi the host was built from, for example `"0.7.0"`. It is not the app's own version, which is [`app.getVersion()`](app-get-version.md).
- `runtime.features` names the optional parts this host has: `audio`, `spatial-audio`, `storages`, `clipboard`, `indexeddb`, `webgpu`, `lottie`, `video`, `hotkeys`, `webview`, `battery`, `process`, `devtools`, `native-aot`, `no-jit`, `no-wasm`. A name is in the set only when the host was built with that part.
- An embedder chooses the features ([Features](../embedding/features.md)). The hosts `sk build` uses have the default set.
- Use `features` for diagnostics and bug reports. To decide whether to call an API, test the API itself (`typeof localStorage`, `appHotkeys.available`), as on the web.
- `Runtime` is the class of `runtime`. It has no constructor to call; it carries the static methods [`Runtime.isAot()`](runtime-is-aot.md) and [`Runtime.isSingleFile()`](runtime-is-single-file.md).

## Examples

### Collect a diagnostics report

```ts
import { app } from "skathi:app";
import { os } from "skathi:os";
import { Runtime, runtime } from "skathi:runtime";

export const report = {
  app: app.getVersion(),
  skathi: runtime.version,
  features: [...runtime.features],
  aot: Runtime.isAot(),
  os: `${os.platform} ${os.release} ${os.arch}`,
};
```

### Name a missing part in an error message

```ts
import { runtime } from "skathi:runtime";

export function describeMissingVideo(): string {
  return runtime.features.has("video")
    ? "This file could not be played."
    : `Skathi ${runtime.version} on this host was built without video.`;
}
```

## Related

- [Runtime.isAot()](runtime-is-aot.md)
- [Runtime.isSingleFile()](runtime-is-single-file.md)
- [app.getVersion()](app-get-version.md)
- [os](os.md)
