# background-color

> Sets the background color of an element.

Source: https://skathi.land/css/background-color/

- Kind: Property (Backgrounds and borders)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/background-color

## Behavior

- Several layers are supported.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `red` | Supported | 0.2.0 |  |
| `transparent` | Supported | 0.2.0 |  |

## Examples

### Highlight the selected row in a list

```vue
<script setup lang="ts">
import { ref } from "vue";

const selected = ref("inbox");
const folders = ["inbox", "drafts", "archive"];
</script>

<template>
  <div v-for="folder in folders" :key="folder" class="row" :class="{ active: folder === selected }" @click="selected = folder">
    {{ folder }}
  </div>
</template>

<style scoped>
.row {
  padding: 6px 12px;
  background-color: transparent;
  transition: background-color 150ms ease;
}
.row:hover {
  background-color: rgb(255 255 255 / 0.06);
}
.row.active {
  background-color: #2563eb;
}
</style>
```

### Fill an icon box with the text color

`currentColor` resolves against the element's own `color`, so changing `color` recolors the fill.

```css
.status-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  color: #22c55e;
  background-color: currentColor;
}
.status-dot.away {
  color: #f59e0b;
}
```

## Edge cases

- `background-color: currentColor` takes the element's computed `color`, including one it inherits. It reads the base `color`: a `:hover` rule that changes `color` does not recolor it.
- A system color such as `Canvas` does not resolve to a concrete value and is dropped with an advisory; `light-dark()` resolves.

## Related

- [background](background.md)
