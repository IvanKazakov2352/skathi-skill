# transform

> Moves, rotates, scales or skews an element without changing the layout.

Source: https://skathi.land/css/transform/

- Kind: Property (Transforms)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/transform

## Behavior

- 2D transforms are supported.
- 2D only: rotation about the X or Y axis, depth and `perspective()` are not applied.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `translate()` | Supported | 0.2.0 |  |
| `rotate()` | Supported | 0.2.0 |  |
| `scale()` | Supported | 0.2.0 |  |
| `skew()` | Supported | 0.2.0 |  |
| `matrix()` | Supported | 0.2.0 |  |
| `translate3d()` | Partial | 0.2.0 | Applies the X and Y offsets. A nonzero Z offset emits an advisory. |
| `scale3d()` | Partial | 0.2.0 | Applies the X and Y scale factors. The Z factor has no effect. |
| `translate() with a calc() mixing % and a length` | Not planned | 0.2.0 | Use a length or a percentage. |
| `perspective()` | Planned | 0.2.0 |  |
| `rotateX()` | Planned | 0.2.0 |  |
| `rotateY()` | Planned | 0.2.0 |  |
| `rotate3d()` | Planned | 0.2.0 |  |
| `translateZ()` | Planned | 0.2.0 |  |
| `matrix3d()` | Planned | 0.2.0 |  |
| `none` | Supported | 0.2.0 |  |
| `translate(1px) rotate(10deg)` | Supported | 0.2.0 |  |
| `rotateX(10deg)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `rotateY(10deg)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `translateZ(1px)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `perspective(100px)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `rotate3d(1, 1, 0, 45deg)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `matrix3d(1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Center a dialog in the window

Percentages in `translate()` resolve against the element's own size.

```css
.dialog {
  position: fixed;
  left: 50%;
  top: 50%;
  width: 360px;
  transform: translate(-50%, -50%);
}
```

### Rotate a disclosure chevron when a section opens

```vue
<script setup lang="ts">
import { ref } from "vue";

const open = ref(false);
</script>

<template>
  <button class="section-toggle" @click="open = !open">
    <span class="chevron" :class="{ open }">›</span>
    Advanced settings
  </button>
</template>

<style scoped>
.chevron {
  display: inline-block;
  transition: transform 150ms ease;
}
.chevron.open {
  transform: rotate(90deg);
}
</style>
```

### Spin a loading indicator

```css
@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
.spinner {
  width: 16px;
  height: 16px;
  border: 2px solid #3f3f46;
  border-top-color: #3b82f6;
  border-radius: 50%;
  animation: spin 800ms linear infinite;
}
```

## Edge cases

- `getBoundingClientRect()`, `getClientRects()` and `IntersectionObserver` report the transformed box. `offsetWidth`, `clientWidth` and `ResizeObserver` keep the layout box, so a `scale()` animation fires no resize.
- Clicks hit the element where it is drawn, not where layout put it.
- Translate, rotate and scale interpolate separately, even between different function lists, so `none` to `rotate(360deg)` makes one full turn.
- `rotateZ()` rotates in the plane. `translate3d()` and `scale3d()` keep their X and Y components. `rotateX(0)` and `rotateY(0)` leave the box unchanged. A 3D rotation through a nonzero X or Y angle is dropped, and the surrounding 2D functions still apply.
- A non-identity `transform` makes a stacking context.

## Related

- [transform-origin](transform-origin.md)
- [translate](translate.md)
- [rotate](rotate.md)
- [scale](scale.md)
- [perspective](perspective.md)
