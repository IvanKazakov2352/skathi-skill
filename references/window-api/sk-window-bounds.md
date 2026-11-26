# <SkWindow bounds>

> Sets where the pop-out opens and how big its client area is, in CSS px.

Source: https://skathi.land/window-api/sk-window-bounds/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow :bounds="{ x: 60, y: 80, width: 320, height: 400 }" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `x` (optional) | `number` | Left edge on the screen. |
| `y` (optional) | `number` | Top edge on the screen. |
| `width` (optional) | `number` | Client width. Default: ``420``. |
| `height` (optional) | `number` | Client height. Default: ``320``. |

## Behavior

- Without both `x` and `y`, the pop-out opens centered on the main window's monitor.
- `x` and `y` are CSS px at the main window's scale. On Windows, the pop-out opens on the monitor they fall on, also one other than the primary.
- It is live: a change moves or resizes the open window, field by field. The values are not clamped.
- A change of another prop keeps the place where the user moved the window.
- It is ignored with `cover="monitor"`.

## Examples

### Open an inspector beside the main window

```vue
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";

const open = ref(false);
const bounds = ref({ x: 0, y: 0, width: 300, height: 480 });

function show() {
  bounds.value = { ...bounds.value, x: screenX + outerWidth + 8, y: screenY };
  open.value = true;
}
</script>

<template>
  <button @click="show">Inspector</button>
  <SkWindow v-if="open" title="Inspector" :bounds="bounds" @close="open = false"><slot /></SkWindow>
</template>
```

## Edge cases

- A `width` or `height` of `0` or less is ignored in a live change.
- There is no getter for the current position. The size comes from `@resize`.

## Limitations

- On Linux under Wayland, `x` and `y` are ignored: the compositor places the window.

## Related

- [<SkWindow @resize>](sk-window-event-resize.md)
- [<SkWindow minWidth>](sk-window-min-width.md)
- [window.screenX / screenY](screen-x.md)
