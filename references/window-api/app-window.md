# appWindow

> The object that reads and controls the app's main window: its state, its size, its title and its events.

Source: https://skathi.land/window-api/app-window/

- Kind: Property (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
import { appWindow } from "skathi:app";

const appWindow: SkAppWindow; // extends EventTarget
```

## Behavior

- It is imported from `skathi:app`. Importing it from `@skathi-native/runtime` still works but is deprecated.
- Its getters and its `is*()` and `get*()` methods are reactive: read inside a template, `computed` or `watch`, they update when the window changes. In Svelte, they are reactive in markup, `$derived` and `$effect`.
- Every verb is synchronous and returns `undefined`. Inside an input handler it applies in the same frame; elsewhere, at the top of the next frame.
- It addresses the main window even in a pop-out's handler. Use the pop-out's component ref for `focus()` and `getBounds()`. To change a pop-out's shader parameters, pass its id to [`setFinalColorParams()`](set-final-color-params.md).
- It is an `EventTarget` for the host events: `close-requested`, `resize`, `focus`, `blur`, `maximize`, `unmaximize`, `minimize`, `restore`, `move`, `movestart`, `moveend`, `resizestart`, `resizeend`, `fullscreenchange` and `backdropchange`. `resize`, `focus` and `blur` also fire on the global `window`.
- Like Tauri's `getCurrentWindow()` or Electron's `BrowserWindow`, with the verbs named the same way.

## Examples

### A status bar that follows the window state

```vue
<script setup lang="ts">
import { appWindow } from "skathi:app";
</script>

<template>
  <footer class="status-bar">
    <span>{{ appWindow.isMaximized() ? "Maximized" : "Windowed" }}</span>
    <span>{{ Math.round(appWindow.getBounds().width) }} px wide</span>
    <span v-if="!appWindow.isFocused()">Inactive</span>
  </footer>
</template>
```

## Edge cases

- There are no `on<event>` handler properties such as `appWindow.onmaximize`. Use `addEventListener`.
- In a unit test without the host, `appWindow` is an inert stand-in: `is*()` methods return `false`, every other key reads as a no-op function, writes are dropped, and each access warns once.
- `event.target === appWindow` holds inside a listener.

## Limitations

- On Linux under Wayland, the verbs that place, hide or pin the window fall back or do nothing; each entry lists the gap.

## Related

- [getCurrentWindow()](get-current-window.md)
- [close-requested](event-close-requested.md)
- [appWindow.chrome](chrome.md)
- [defineWindow()](define-window.md)
