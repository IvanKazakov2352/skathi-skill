# rem

> A length relative to the root element's font size.

Source: https://skathi.land/css/unit-rem/

- Kind: Unit (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/length

## Examples

### Scale the whole interface from one root size

```css
:root {
  font-size: 15px;
}
.card {
  padding: 1rem;
  gap: 0.5rem;
  border-radius: 0.75rem;
}
```

### Apply a text size preference

Every `rem` length in your stylesheets follows the root element's font size.

```vue
<script setup lang="ts">
import { ref, watch } from "vue";

const size = ref(16);
watch(size, (px) => (document.documentElement.style.fontSize = px + "px"));
</script>

<template>
  <input v-model.number="size" type="range" min="12" max="22" class="text-size" />
</template>
```

## Edge cases

- The root element's own `rem` lengths use 16px, since `1rem` is defined by its font size.
- Changing the root font size at runtime recompiles the stylesheet so every `rem` moves.
- A root font size outside 1px to 200px is refused, and `rem` keeps its previous size.

## Related

- [em](unit-em.md)
