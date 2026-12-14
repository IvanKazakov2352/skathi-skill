# app.quit()

> Ends the app with an exit code, the way `appWindow.close()` does.

Source: https://skathi.land/std/app-quit/

- Kind: Function (skathi:app)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/app.rs)

## Syntax

```ts
import { app } from "skathi:app";

app.quit(options?: { exitCode?: number; }): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `options.exitCode` (optional) | `number` | The process's exit code, an integer from 0 to 255. Default: `0`. |

Returns: Nothing. The call returns and the app closes behind it.

## Behavior

- `pagehide` fires once. `close-requested` and `beforeunload` are not asked.
- Every window hides at once and the teardown runs behind them, under the same deadline as [`appWindow.close()`](../window-api.md). See [Closing, hiding and quitting](../guides/closing-and-background.md).
- In an embedded app, `quit()` tells the embedder the app closed. `Exit::exit_code` carries the code.

## Examples

### Exit with a code when startup fails

```ts
import { app } from "skathi:app";

declare function migrate(): Promise<boolean>;

if (!(await migrate())) app.quit({ exitCode: 3 });
```

### Save before the app ends

```ts
import { app } from "skathi:app";

declare function saveDraft(): void;

addEventListener("pagehide", () => saveDraft());

export function quitFromMenu(): void {
  app.quit();
}
```

## Edge cases

- An `exitCode` that is not an integer from 0 to 255 (`1.5`, `-1`, `256`, a string) throws a `TypeError` and the app keeps running.
- Calling `quit()` again while the app is closing does nothing.

## Related

- [app](app.md)
- [app.restart()](app-restart.md)
