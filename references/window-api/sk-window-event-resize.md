# <SkWindow @resize>

> Fires with the pop-out's size and scale when it first paints and whenever they change.

Source: https://skathi.land/window-api/sk-window-event-resize/

- Kind: Event (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow @resize="(metrics: SkWindowMetrics) => void" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `metrics.width` | `number` | The pop-out's content width in its CSS px. |
| `metrics.height` | `number` | The pop-out's content height in its CSS px. |
| `metrics.scale` | `number` | The pop-out's own display scale. |

## Behavior

- It is the only way to read a pop-out's size from JS: `innerWidth` is the main window's.
- It also updates the exposed `width`, `height` and `scale`.
- In Svelte, it is the `onresize` callback prop.

## Examples

### Switch the palette to a grid when it is wide

`@media (min-width: 360px)` inside the pop-out does the same from CSS.

```vue
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow, type SkWindowMetrics } from "@skathi-native/runtime";

const wide = ref(false);
const onResize = (m: SkWindowMetrics) => (wide.value = m.width > 360);
</script>

<template>
  <SkWindow title="Palette" @resize="onResize">
    <div :class="wide ? 'grid' : 'list'"><slot /></div>
  </SkWindow>
</template>
```

## Related

- [<SkWindow> width](sk-window-width.md)
- [<SkWindow> scale](sk-window-scale.md)
- [resize](event-resize.md)
