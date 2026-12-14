# border-color

> Sets the color of an element's border.

Source: https://skathi.land/css/border-color/

- Kind: Shorthand (Backgrounds and borders)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/border-color

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `red` | Supported | 0.2.0 |  |
| `transparent` | Supported | 0.2.0 |  |

## Examples

### Mark an invalid field

```vue
<script setup lang="ts">
import { computed, ref } from "vue";

const email = ref("");
const invalid = computed(() => email.value !== "" && !email.value.includes("@"));
</script>

<template>
  <input v-model="email" class="field" :class="{ invalid }" placeholder="you@example.com" />
</template>

<style scoped>
.field {
  border: 1px solid #3f3f46;
  transition: border-color 150ms ease;
}
.field.invalid {
  border-color: #ef4444;
}
</style>
```

### Color one side as an active-tab marker

```css
.tab {
  border-bottom: 2px solid transparent;
}
.tab[aria-selected="true"] {
  border-bottom-color: #3b82f6;
}
```

## Edge cases

- `currentColor` resolves against the element's own `color`, so a child with its own `color` gets its own border color.

## Related

- [border](border.md)
