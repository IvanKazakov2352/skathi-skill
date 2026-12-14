# app.restart()

> Ends the app as `quit()` does and starts it again, with the same arguments or with new ones.

Source: https://skathi.land/std/app-restart/

- Kind: Function (skathi:app)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/app.rs)

## Syntax

```ts
import { app } from "skathi:app";

app.restart(options?: { args?: string[]; }): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `options.args` (optional) | `string[]` | The command-line arguments of the new process. Default: `the arguments this process was started with`. |

Returns: Nothing. The call returns and the app closes behind it.

## Behavior

- The new process is started before the teardown begins.
- A single-instance app restarts correctly: the new process waits for this one to end.
- On Windows the same executable is started. On macOS it is the executable in the bundle. On Linux it is the AppImage (`$APPIMAGE`), else the executable.
- If the new process cannot be started, the app still closes. The host log gets a `[shutdown] app.restart` line with the reason.

## Examples

### Restart to apply a setting

```ts
import { app } from "skathi:app";

export function applyGpuSetting(enabled: boolean): void {
  localStorage.setItem("gpu", String(enabled));
  app.restart();
}
```

### Restart with other arguments

```ts
import { app } from "skathi:app";

export function restartInSafeMode(): void {
  app.restart({ args: ["--safe-mode"] });
}
```

## Edge cases

- `args` that is not an array of strings throws a `TypeError` and the app keeps running.
- In an app that runs inside another program, `restart()` throws an `Error` named `NotSupportedError`: the process is the embedder's. Ask the embedder to restart through a [native module](../embedding/native-modules.md).
- Calling `restart()` while the app is closing does nothing: no second process is started.

## Limitations

- In an app that runs inside another program, `restart()` throws an `Error` named `NotSupportedError`: the process is the embedder's. Ask the embedder to restart through a [native module](../embedding/native-modules.md).

## Related

- [app](app.md)
- [app.quit()](app-quit.md)
- [Runtime.isSingleFile()](runtime-is-single-file.md)
