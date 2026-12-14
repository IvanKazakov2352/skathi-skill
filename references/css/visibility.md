# visibility

> Shows or hides an element without changing the layout.

Source: https://skathi.land/css/visibility/

- Kind: Property (Box model and sizing)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/visibility

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `hidden` | Supported | 0.2.0 |  |
| `visible` | Supported | 0.2.0 |  |

## Examples

### Show a row's timestamp on hover without shifting the layout

```css
.message .timestamp {
  visibility: hidden;
}
.message:hover .timestamp {
  visibility: visible;
}
```

### Hide a popover until it is measured

The hidden popover keeps its box, so it can be measured before it is shown.

```vue
<script setup lang="ts">
import { onMounted, ref } from "vue";

const ready = ref(false);
const top = ref(0);
const popover = ref<HTMLElement | null>(null);

onMounted(() => {
  top.value = -popover.value!.getBoundingClientRect().height;
  ready.value = true;
});
</script>

<template>
  <div
    ref="popover"
    class="popover"
    :style="{ top: top + 'px', visibility: ready ? 'visible' : 'hidden' }"
  >
    <slot />
  </div>
</template>
```

## Edge cases

- An element inside a `visibility: hidden` box refuses `focus()`; a `visibility` change written on the line before `focus()` already counts.
- A descendant that does not declare `visibility` reads `hidden` from `getComputedStyle()`.

## Limitations

- `collapse` behaves as `hidden`.
- A child with `visibility: visible` inside a `visibility: hidden` box stays hidden and takes no pointer events.
