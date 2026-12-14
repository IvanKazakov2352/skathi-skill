# cursor

> Sets the mouse cursor shown over an element.

Source: https://skathi.land/css/cursor/

- Kind: Property (Interaction)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/cursor

## Behavior

- Native cursors are used.
- A `url()` image is not loaded: the fallback keyword shows. A keyword the OS has no cursor for shows the arrow.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `help, progress, wait, move, all-scroll` | Partial | 0.4.0 | The system cursor on Windows and Linux; macOS has no public cursor for them and shows the arrow. |
| `cell` | Supported | 0.4.0 | The system `cell` cursor on Linux, the crosshair on Windows and macOS. |
| `no-drop` | Supported | 0.4.0 | The system cursor on Linux, `not-allowed`'s on Windows and macOS. |
| `zoom-in, zoom-out` | Partial | 0.4.0 | The system cursor on Linux; Windows and macOS show the arrow. |
| `none` | Partial | 0.4.0 | Hides the cursor on Windows; macOS and Linux show the arrow. |
| `grab, grabbing, copy, context-menu` | Partial | 0.2.0 | Windows has no system cursor for these and shows the arrow; macOS and Linux show theirs. |
| `url()` | Partial | 0.2.0 | The image is not loaded: the first fallback keyword shows. |
| `pointer` | Supported | 0.2.0 |  |
| `text` | Supported | 0.2.0 |  |
| `wait` | Supported | 0.2.0 |  |
| `url(hand.png) 4 4, pointer` | Supported | 0.2.0 |  |

## Examples

### Show grab and grabbing on a draggable card

```vue
<script setup lang="ts">
import { ref } from "vue";

const dragging = ref(false);
</script>

<template>
  <div class="board-card" :class="{ dragging }" @mousedown="dragging = true" @mouseup="dragging = false">
    Design review
  </div>
</template>

<style scoped>
.board-card {
  cursor: grab;
}
.board-card.dragging {
  cursor: grabbing;
}
</style>
```

### Mark resize handles and disabled actions

```css
.column-resizer {
  width: 6px;
  cursor: col-resize;
}
.row-resizer {
  height: 6px;
  cursor: row-resize;
}
.toolbar button:disabled {
  cursor: not-allowed;
}
```

## Edge cases

- `move` and `all-scroll` share the four-way arrow on Windows, and `no-drop` shows `not-allowed` there.
- The diagonal resize cursors come in two shapes: `nwse-resize`, `nw-resize` and `se-resize` show one, and `nesw-resize`, `ne-resize` and `sw-resize` the other.
- `getComputedStyle(el).cursor` reads the keyword, inherited from the nearest ancestor that sets one.
