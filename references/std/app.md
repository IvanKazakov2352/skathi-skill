# app

> Ends the app, starts it again, reads its version, and sets how far the wheel scrolls.

Source: https://skathi.land/std/app/

- Kind: Object (skathi:app)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/app.rs)

## Syntax

```ts
import { app } from "skathi:app";

/** Ends the app as `appWindow.close()` does: `pagehide` fires, `close-requested` and `beforeunload`
are not asked. `exitCode` (0 to 255, default 0) is the process's exit code. */
app.quit(options?: { exitCode?: number; }): void
/** Ends the app and starts it again with the same arguments, or with `args`. Throws
`NotSupportedError` when the app runs inside another program. */
app.restart(options?: { args?: string[]; }): void
/** `"version"` from sk.config.json, else package.json's; `"0.0.0"` without either. */
app.getVersion(): string
/** How far a mouse-wheel notch scrolls the app's scroll containers, text areas and editors, as a
multiple of a browser's distance; starts at sk.config.json `input.wheelScrollScale`, else 1. Kept
between 0.1 and 10; a value that is not a finite number above 0 throws a `TypeError`.
`WheelEvent` deltas and touchpad scrolling are not scaled. */
app.wheelScrollScale: number
/** Animate mouse-wheel steps unless the system requests reduced motion. Defaults to `input.smoothWheel` or true. */
app.smoothWheel: boolean
```

## Behavior

- The module also exports the `app*` objects listed with it here; each has its page in the [App API](../app-api.md) or [Window API](../window-api.md) reference. Importing them from `@skathi-native/runtime` still works but is deprecated.
- `quit()` and `restart()` end the app the way [`appWindow.close()`](../window-api.md) does. See [Closing, hiding and quitting](../guides/closing-and-background.md).
- `getVersion()` is the app's own version. The version of Skathi is [`runtime.version`](runtime.md).
- The three methods work on Windows, macOS and Linux. In an embedded app `quit()` tells the embedder the app closed, `restart()` throws, and `getVersion()` reads the embedder's payload.

## Examples

### Show the version and offer a restart

```vue
<script setup lang="ts">
import { app } from "skathi:app";

const version = app.getVersion();
</script>

<template>
  <footer>
    <span>Version {{ version }}</span>
    <button @click="app.restart()">Restart</button>
    <button @click="app.quit()">Quit</button>
  </footer>
</template>
```

## Related

- [app.quit()](app-quit.md)
- [app.restart()](app-restart.md)
- [app.getVersion()](app-get-version.md)
- [app.wheelScrollScale](app-wheel-scroll-scale.md)
- [runtime](runtime.md)
