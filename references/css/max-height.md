# max-height

> Sets the largest height an element's box can grow to.

Source: https://skathi.land/css/max-height/

- Kind: Property (Box model and sizing)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/max-height

## Behavior

- Lengths, percentages, `auto`, `none` and `calc()` are supported. Use `min-content`, `max-content` or `fit-content` to size the box from its contents.
- The stretch sizing keyword is not supported. Use 100% and account for margins separately.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `min-content` | Supported | 0.2.0 |  |
| `max-content` | Supported | 0.2.0 |  |
| `fit-content` | Supported | 0.2.0 |  |
| `calc-size()` | Supported | 0.4.0 | Sizes the box from its `auto`, `min-content`, `max-content`, `fit-content` or `content` size; see `calc-size()`. |
| `none` | Supported | 0.2.0 |  |
| `10px` | Supported | 0.2.0 |  |
| `calc-size(fit-content, size * .5)` | Supported | 0.4.0 |  |
| `stretch` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Let a dropdown scroll past a height

```css
.dropdown-menu {
  max-height: 320px;
  overflow-y: auto;
}
```

### Expand a collapsible section with a transition

```vue
<script setup lang="ts">
import { ref } from "vue";

const open = ref(false);
</script>

<template>
  <button @click="open = !open">Details</button>
  <div class="details" :class="{ open }"><slot /></div>
</template>

<style scoped>
.details {
  max-height: 0;
  overflow: hidden;
  transition: max-height 200ms ease;
}
.details.open {
  max-height: 400px;
}
</style>
```

## Edge cases

- `max-height: none` removes a cap set by an earlier rule.

## Related

- [height](height.md)
- [min-height](min-height.md)
