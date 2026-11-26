# width

> Sets the width of an element's box.

Source: https://skathi.land/css/width/

- Kind: Property (Box model and sizing)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/width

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

### Collapse a sidebar to an icon rail

```vue
<script setup lang="ts">
import { ref } from "vue";

const collapsed = ref(false);
</script>

<template>
  <aside class="sidebar" :class="{ collapsed }">
    <button @click="collapsed = !collapsed">Toggle</button>
  </aside>
</template>

<style scoped>
.sidebar {
  width: 240px;
  flex-shrink: 0;
  transition: width 180ms ease;
}
.sidebar.collapsed {
  width: 56px;
}
</style>
```

### Fill a row minus a fixed gutter

```css
.composer-input {
  width: calc(100% - 40px);
}
```

## Edge cases

- A percentage, alone or inside `calc()`, resolves against the containing block's width.
- Size comparisons such as `width: min(100%, 640px)` follow the containing block when it resizes.
- `CSS.supports("width", "min-content")` answers `false`, as it does for the other ignored sizing keywords.

## Related

- [height](height.md)
- [min-width](min-width.md)
- [min-height](min-height.md)
- [max-width](max-width.md)
- [max-height](max-height.md)
