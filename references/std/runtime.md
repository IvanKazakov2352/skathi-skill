# runtime

> The Skathi version of the host and the optional parts it was built with.

Source: https://skathi.land/std/runtime/

- Kind: Object (skathi:runtime)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `gc` collects and measures the worker's own heap, and its `pressure` event fires as on the page. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/runtime.rs)

## Syntax

```ts
import { runtime, Runtime } from "skathi:runtime";

/** The Skathi version of the host, not the app's own (`app.getVersion()`). */
readonly runtime.version: string
readonly runtime.edition: Edition
/** The optional parts this host was built with. */
readonly runtime.features: ReadonlySet<Feature>
runtime.memoryUsage(): MemoryUsage

Runtime.isAot(): boolean

Runtime.isSingleFile(): boolean
```

## Behavior

- `runtime.version` is the version of Skathi the host was built from, for example `"0.7.0"`. It is not the app's own version, which is [`app.getVersion()`](app-get-version.md).
- `runtime.edition` is the set of APIs the host was built for: `"desktop"`, `"iot"` or `"mobile"`. It is the `edition` in the app's sk.config.json, `"desktop"` unless set; [Editions](../guides/editions.md) says what each one carries.
- `runtime.features` names the optional parts this host has: `audio`, `spatial-audio`, `storages`, `clipboard`, `indexeddb`, `webgpu`, `lottie`, `video`, `hotkeys`, `gamepad`, `webview`, `battery`, `ffi`, `fs`, `process`, `serial`, `hid`, `usb`, `sockets`, `tray`, `notifications`, `dialogs`, `share`, `webauthn`, `media-session`, `capture`, `network`, `badge`, `power`, `x11`, `accessibility`, `xdg-portal`, `keyring`, `devtools`, `native-aot`, `no-jit`, `no-wasm`. A name is in the set only when the host was built with that part.
- An embedder chooses the features ([Features](../embedding/features.md)). The desktop hosts `sk build` uses have the default set, and the iot hosts the set of their [edition](../guides/editions.md).
- Use `features` for diagnostics and bug reports. To decide whether to call an API, test the API itself (`typeof localStorage`, `appHotkeys.available`), as on the web.
- `Runtime` is the class of `runtime`. It has no constructor to call; it carries the static methods [`Runtime.isAot()`](runtime-is-aot.md) and [`Runtime.isSingleFile()`](runtime-is-single-file.md).
- [`runtime.memoryUsage()`](runtime-memory-usage.md) tells how much memory the app uses.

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

## Types

### Edition

The set of APIs the host was built for.

```ts
// `skathi:runtime`: the Skathi this app runs on, how the app reached it, and its JS heap. The host
// installs the objects.
export type Edition = "desktop" | "iot" | "mobile";
```

### Feature

A part a host can be built without, or how its engine was built.

```ts
export type Feature = "audio" | "spatial-audio" | "storages" | "clipboard" | "indexeddb" | "webgpu" | "lottie" | "video" | "hotkeys" | "gamepad" | "webview" | "battery" | "ffi" | "fs" | "sqlite" | "process" | "serial" | "hid" | "usb" | "sockets" | "tray" | "notifications" | "dialogs" | "share" | "webauthn" | "media-session" | "capture" | "network" | "badge" | "power" | "accessibility" | "xdg-portal" | "keyring" | "devtools" | "native-aot" | "no-jit" | "no-wasm";
```

### MemoryUsage

Bytes, in the shape of Node's `process.memoryUsage()`.

```ts
export interface MemoryUsage {
    /** The process's resident memory, as the OS counts it. */
    rss: number;
    /** The JS heap without `external`, as Node counts it. */
    heapTotal: number;
    heapUsed: number;
    /** Held outside the JS heap by JS objects: ArrayBuffers, big strings. */
    external: number;
    /** The part of `external` that is ArrayBuffer and SharedArrayBuffer bytes. */
    arrayBuffers: number;
}
```

## Related

- [Runtime.isAot()](runtime-is-aot.md)
- [Runtime.isSingleFile()](runtime-is-single-file.md)
- [runtime.memoryUsage()](runtime-memory-usage.md)
- [app.getVersion()](app-get-version.md)
- [os](os.md)
