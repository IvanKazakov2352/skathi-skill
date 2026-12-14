# opacity

> Sets how transparent an element is, together with its content.

Source: https://skathi.land/css/opacity/

- Kind: Property (Effects)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/opacity

## Behavior

- A number or a percentage.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0.5` | Supported | 0.2.0 |  |
| `50%` | Supported | 0.2.0 |  |

## Examples

### Fade a toast in and out

```vue
<script setup lang="ts">
import { ref } from "vue";

const shown = ref(false);
function notify() {
  shown.value = true;
  setTimeout(() => (shown.value = false), 2500);
}
</script>

<template>
  <button @click="notify">Save</button>
  <div class="toast" :class="{ shown }">Draft saved</div>
</template>

<style scoped>
.toast {
  opacity: 0;
  transition: opacity 200ms ease;
}
.toast.shown {
  opacity: 1;
}
</style>
```

### Dim a disabled control

```css
button:disabled {
  opacity: 0.45;
  cursor: default;
}
```

## Edge cases

- `opacity` below `1` makes a stacking context: a `z-index: 100` child stays inside it and paints under a later sibling with `z-index: 10`.
