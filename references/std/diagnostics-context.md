# diagnostics.context()

> The machine, the GPU, the app, the Skathi host and the locale, as an error report describes them.

Source: https://skathi.land/std/diagnostics-context/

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

diagnostics.context(): DiagnosticsContext
```

Returns: A new `DiagnosticsContext` object, read when it is called.

## Behavior

- `os`: the system's `name` (`"Windows"`, `"macOS"`, or the Linux distribution's name), its `version` and, on Linux, the `kernelVersion`.
- `device`: the machine's `arch` (`"x64"` or `"arm64"`, an x64 host under emulation included), the `cpu`, the number of `cores`, the bytes of `memory`, and the primary window's `screen` in CSS pixels with its `scale`.
- `gpu`: the adapter the primary window renders with, where the renderer names it: `name`, `vendor`, `driver` and whether it is a `software` renderer.
- `app`: the app's `name`, `version`, `startTime` in milliseconds since the epoch, and `build`, the SHA-256 of the app's package in hex, absent under `sk dev`.
- `runtime`: the Skathi `version` of the host, its `edition`, and `engine`, `"aot"` while the app's code runs from its native image and `"jit"` otherwise.
- `culture`: the `locale` and the `timeZone`.

## Examples

### Describe the machine in a support ticket

```ts
import { diagnostics } from "skathi:diagnostics";

const { os, device, gpu, runtime } = diagnostics.context();
export const summary = `${os.name} ${os.version}, ${device.arch}, ${gpu?.name ?? "unknown GPU"}, Skathi ${runtime.version} (${runtime.engine})`;
```

## Related

- [diagnostics](diagnostics.md)
- [runtime](runtime.md)
- [os](os.md)
