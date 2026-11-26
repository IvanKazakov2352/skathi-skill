# <SkWindow @show>

> Fires when the pop-out appears, with the time it took to paint.

Source: https://skathi.land/window-api/sk-window-event-show/

- Kind: Event (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: supported since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow @show="(shown: { firstFrameMs: number; width: number; height: number; scale: number }) => void" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `shown.firstFrameMs` | `number` | Milliseconds from the open or the show request to the first frame. |
| `shown.width` | `number` | Client width in CSS px. |
| `shown.height` | `number` | Client height in CSS px. |
| `shown.scale` | `number` | The pop-out's display scale. |

## Behavior

- It fires once when the pop-out first appears, whether it opens visible or starts hidden, and again each time `visible` goes from `false` to `true`.
- In Svelte, it is the `onshow` callback prop.

## Examples

### Measure how fast the overlay appears

```vue
<script setup lang="ts">
import { SkWindow } from "@skathi-native/runtime";

defineProps<{ shown: boolean }>();
</script>

<template>
  <SkWindow cover="monitor" :visible="shown" @show="(s) => console.info('overlay in', Math.round(s.firstFrameMs), 'ms')">
    <slot />
  </SkWindow>
</template>
```

## Related

- [<SkWindow visible>](sk-window-visible.md)
- [<SkWindow @hide>](sk-window-event-hide.md)
- [<SkWindow @open>](sk-window-event-open.md)
