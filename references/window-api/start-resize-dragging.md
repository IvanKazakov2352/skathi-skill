# appWindow.startResizeDragging()

> Starts resizing the main window from one edge or corner with the mouse, from a `pointerdown` handler.

Source: https://skathi.land/window-api/start-resize-dragging/

- Kind: Method (Title bar and chrome)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported since 0.9.0, macOS: supported since 0.13.0, Linux: supported since 0.9.0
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

- The edge follows the mouse until the user releases the button. The minimum and maximum size and the aspect ratio apply during the drag. Listen for `resizestart` and `resizeend` on `appWindow`.
- On macOS, call it from a left-button press in the main window. Set a resize cursor on the grip so it also appears on a floating panel while another app is active.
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
- It targets the main window. On macOS a press in a pop-out cannot start a resize of the main window.

## Related

- [appWindow.startDragging()](start-dragging.md)
- [window.resizable](config-window-resizable.md)
- [movestart / resizestart](event-movestart.md)
- [moveend / resizeend](event-moveend.md)
