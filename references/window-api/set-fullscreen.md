# appWindow.setFullscreen()

> Puts the main window in fullscreen or takes it out.

Source: https://skathi.land/window-api/set-fullscreen/

- Kind: Method (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.setFullscreen(on: boolean, options?: { transition?: "system" | "fade" }): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `on` | `boolean` | `true` enters fullscreen, `false` leaves it. |

Returns: `undefined`.

## Behavior

- Asking for the current state does nothing.
- The default transition is system. With transition set to fade, macOS covers the content in black before AppKit captures it and reveals it over 150 ms after completion or cancellation. Window opacity stays at its configured value. Reduced motion, Windows and Linux use the system transition.
- On Windows, fullscreen covers the monitor the window is on, and leaving restores the exact windowed or maximized rectangle.
- In fullscreen, `display-mode` is `fullscreen`, `env(titlebar-area-*)` is undefined, and the caption buttons from `titleBarOverlay` are hidden.
- It does not set `document.fullscreenElement`, and Escape does not leave it. Use `element.requestFullscreen()` for that behavior.

## Examples

### Toggle presentation mode with F11

```vue
<script setup lang="ts">
import { onMounted, onUnmounted } from "vue";
import { appWindow } from "skathi:app";

function onKey(e: KeyboardEvent) {
  if (e.key !== "F11") return;
  e.preventDefault();
  appWindow.setFullscreen(!appWindow.isFullscreen());
}

onMounted(() => addEventListener("keydown", onKey));
onUnmounted(() => removeEventListener("keydown", onKey));
</script>

<template>
  <slot />
</template>
```

## Edge cases

- While the window is hidden, the call is kept and the window shows in fullscreen.

## Limitations

- On macOS, it is native fullscreen in its own Space, with the animation. The backdrop is not drawn there, so `effectiveBackdrop` reads `none`.
- On Linux, the window manager decides whether to grant it.

## Related

- [appWindow.isFullscreen()](is-fullscreen.md)
- [Element.requestFullscreen()](request-fullscreen.md)
- [fullscreenchange (appWindow)](event-fullscreenchange.md)
- [@media (display-mode)](display-mode.md)
