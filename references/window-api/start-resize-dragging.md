# appWindow.startResizeDragging()

> Starts resizing the main window from one edge or corner with the mouse, from a `pointerdown` handler.

Source: https://skathi.land/window-api/start-resize-dragging/

- Kind: Method (Title bar and chrome)
- Status in Skathi: Partial since 0.9.0
- Platforms: Windows: supported, macOS: not planned, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.startResizeDragging(direction?: string): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `direction` (optional) | `string` | The edge, in Tauri's spelling and case: `North`, `NorthEast`, `East`, `SouthEast`, `South`, `SouthWest`, `West` or `NorthWest`. Without it, the edge nearest the pointer: a corner when the pointer is within 8 CSS px of two edges, otherwise the closer edge. |

Returns: `undefined`. An unknown direction throws a `TypeError`.

## Behavior

- It hands the press to the platform's window resize, which follows the mouse and ends when the user releases the button. The minimum and maximum size and the aspect ratio apply during it.
- On Windows the resize starts after the handler returns, and the page keeps running while the window resizes. It needs the left button still held then; after a release it does nothing.
- On Windows a finger on a touch screen can start it too: the edge follows the finger until it lifts, within the same size limits, and the finger's contact ends with `pointercancel` when the resize begins.
- It is for resize strips the app draws inside its own edges, under `titleBarStyle: "hidden"`. See [Custom title bar](../guides/custom-title-bar.md#resize-strips).
- Like Tauri's `startResizeDragging()`.

## Examples

### Resize strips on the right edge and the bottom-right corner

```vue
<script setup lang="ts">
import { appWindow } from "skathi:app";
</script>

<template>
  <div class="strip east" @pointerdown="appWindow.startResizeDragging('East')" />
  <div class="strip corner" @pointerdown="appWindow.startResizeDragging('SouthEast')" />
</template>

<style scoped>
.strip { position: fixed; }
.east { right: 0; top: 10px; bottom: 10px; width: 5px; cursor: e-resize; }
.corner { right: 0; bottom: 0; width: 10px; height: 10px; cursor: se-resize; }
</style>
```

## Edge cases

- A maximized or fullscreen window does not resize, and neither does one created with `resizable: false`.
- From a pop-out, it resizes the main window, as `startDragging()` moves it.

## Limitations

- macOS: it does nothing and logs an advisory once. AppKit has no call that starts a resize from inside the window; the window's own edges resize it.

## Related

- [appWindow.startDragging()](start-dragging.md)
- [window.resizable](config-window-resizable.md)
