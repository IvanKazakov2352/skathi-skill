# app

> Ends the app, starts it again, reads its version, and sets how far the wheel scrolls.

Source: https://skathi.land/std/app/

- Kind: Object (skathi:app)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.

## Syntax

```ts
import { app } from "skathi:app";

app.quit(options?: { exitCode?: number }): void
app.restart(options?: { args?: string[] }): void
app.getVersion(): string
app.wheelScrollScale: number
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
