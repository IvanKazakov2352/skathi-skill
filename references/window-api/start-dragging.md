# appWindow.startDragging()

> Starts moving the main window with the mouse or a finger, from a `pointerdown` handler.

Source: https://skathi.land/window-api/start-dragging/

- Kind: Method (Title bar and chrome)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: supported since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.startDragging(): void
```

Returns: `undefined`.

## Behavior

- It hands the press to the platform's window move, which ends when the user releases the button.
- On Windows the move starts after the handler returns, and the page keeps running while the window moves: timers, `requestAnimationFrame`, animations and `<sk-surface>` content. It needs the left button still held then; after a release it does nothing.
- On Windows a finger on a touch screen can start it too, from `pointerdown` or `touchstart`: the window follows the finger until it lifts, and the finger's contact ends with `pointercancel` and `touchcancel` when the move begins. Snap layouts are not offered then, and a maximized window stays put. A finger's `mousedown` comes only after it lifts from a tap, too late to start a move.
- An `app-region: drag` area does the same without code, and also maximizes on double-click.
- Like Tauri's `startDragging()`.

## Examples

### A grip that moves a borderless mini player

```vue
<script setup lang="ts">
import { appWindow } from "skathi:app";

function grab(e: PointerEvent) {
  if (e.button === 0) appWindow.startDragging();
}
</script>

<template>
  <div class="grip" @pointerdown="grab" />
</template>
```

## Edge cases

- The `mouseup` that ends the drag may not reach the page; listen for `moveend` on `appWindow`, which fires when the move is over.

## Related

- [app-region](app-region.md)
- [appWindow.startResizeDragging()](start-resize-dragging.md)
- [moveend / resizeend](event-moveend.md)
