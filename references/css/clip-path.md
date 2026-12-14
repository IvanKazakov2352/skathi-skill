# clip-path

> Clips an element to a shape, hiding what is outside it.

Source: https://skathi.land/css/clip-path/

- Kind: Property (Effects)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/clip-path

## Behavior

- Basic shapes and `path()`; `url()` is not applied.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `inset()` | Supported | 0.2.0 |  |
| `circle()` | Supported | 0.2.0 |  |
| `ellipse()` | Supported | 0.2.0 |  |
| `polygon()` | Supported | 0.2.0 |  |
| `path()` | Supported | 0.2.0 |  |
| `a box keyword` | Supported | 0.2.0 |  |
| `url(#id)` | Partial | 0.2.0 | On an SVG shape, its inline style, presentation attribute or a stylesheet inside the SVG can reference a local `<clipPath>`. |
| `xywh()` | Not planned | 0.2.0 |  |
| `rect()` | Not planned | 0.2.0 |  |
| `circle(50%)` | Supported | 0.2.0 |  |
| `path("M0 0L10 10")` | Supported | 0.2.0 |  |
| `url(#c)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Cut a hexagonal avatar

```css
.hex-avatar {
  width: 64px;
  height: 64px;
  object-fit: cover;
  clip-path: polygon(25% 0, 75% 0, 100% 50%, 75% 100%, 25% 100%, 0 50%);
}
```

### Reveal a panel by animating its inset

`clip-path` does not transition, so a frame loop rewrites it.

```vue
<script setup lang="ts">
import { ref } from "vue";

const panel = ref<HTMLElement | null>(null);
function reveal() {
  const start = performance.now();
  const step = (now: number) => {
    const t = Math.min((now - start) / 300, 1);
    panel.value!.style.clipPath = "inset(0 " + (1 - t) * 100 + "% 0 0)";
    if (t < 1) requestAnimationFrame(step);
  };
  requestAnimationFrame(step);
}
</script>

<template>
  <button @click="reveal">Show details</button>
  <div ref="panel" class="details" style="clip-path: inset(0 100% 0 0)">Order #4821</div>
</template>
```

## Edge cases

- The clip applies to hit testing too: a click outside the shape reaches what is behind.
- The border, `box-shadow` and positioned descendants outside the shape are cut.
- The shape moves with the element's `transform`.
- `inset(50%)` hides the element and it receives no clicks.
- `path()` takes `evenodd` (`path(evenodd, '…')`) to cut holes in overlapping subpaths.

## Limitations

- App stylesheets cannot use a `url()` clip reference, `xywh()` or `rect()`.

## Related

- [clip](clip.md)
- [mask](mask.md)
