# atan2()

> Returns the angle of a point from its y and x coordinates.

Source: https://skathi.land/css/function-atan2/

- Kind: Function (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/atan2

## Behavior

- Supported with constant arguments.

## Examples

### Aim an arrow at the pointer

```vue
<script setup lang="ts">
import { ref } from "vue";

const delta = ref({ x: 1, y: 0 });

function track(event: PointerEvent) {
  const box = (event.currentTarget as HTMLElement).getBoundingClientRect();
  delta.value = { x: event.clientX - box.left - box.width / 2, y: event.clientY - box.top - box.height / 2 };
}
</script>

<template>
  <div class="compass" @pointermove="track" :style="{ '--dx': delta.x + 'px', '--dy': delta.y + 'px' }">
    <div class="compass-arrow" />
  </div>
</template>

<style>
.compass-arrow {
  transform: rotate(atan2(var(--dy), var(--dx)));
}
</style>
```

## Edge cases

- Both arguments must have the same type and resolve when parsed, such as two px lengths or two numbers; `atan2(1em, 4px)` is invalid.
- `var()` arguments count as constant: they are substituted before the function is evaluated, so the function can take a value set from script.
