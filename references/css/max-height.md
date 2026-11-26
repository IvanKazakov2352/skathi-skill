# max-height

> Sets the largest height an element's box can grow to.

Source: https://skathi.land/css/max-height/

- Kind: Property (Box model and sizing)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/max-height

## Behavior

- Lengths, percentages, `auto`, `none` and `calc()` are supported.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `min-content` | Not planned | 0.2.0 | Ignored without an advisory; use flex or grid sizing. |
| `max-content` | Not planned | 0.2.0 | Ignored without an advisory; use flex or grid sizing. |
| `fit-content` | Not planned | 0.2.0 | Ignored without an advisory; use flex or grid sizing. |
| `stretch` | Not planned | 0.2.0 | Ignored without an advisory; use flex or grid sizing. |
| `calc-size()` | Supported | 0.4.0 | Sizes the box from its `auto`, `min-content`, `max-content`, `fit-content` or `content` size; see `calc-size()`. |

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
