# transform-origin

> Sets the point a transform is applied around.

Source: https://skathi.land/css/transform-origin/

- Kind: Property (Transforms)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/transform-origin

## Behavior

- Lengths, percentages and keywords are supported.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `center` | Supported | 0.2.0 |  |
| `0 0` | Supported | 0.2.0 |  |

## Examples

### Grow a dropdown out of its corner

```vue
<script setup lang="ts">
import { ref } from "vue";

const open = ref(false);
</script>

<template>
  <button @click="open = !open">Options</button>
  <div class="menu" :class="{ open }">Rename · Duplicate · Delete</div>
</template>

<style scoped>
.menu {
  position: absolute;
  right: 0;
  transform-origin: top right;
  transform: scale(0.95);
  opacity: 0;
  transition: transform 120ms ease-out, opacity 120ms ease-out;
}
.menu.open {
  transform: scale(1);
  opacity: 1;
}
</style>
```

### Zoom a preview from its top-left corner

```css
.page-preview {
  transform-origin: 0 0;
  transform: scale(2);
}
```

## Edge cases

- Declaring `transform-origin` alone leaves the element untransformed.
- Percentages resolve against the element's own box; the initial value is `50% 50%`.

## Limitations

- A keyword with an offset and `calc()` are not supported.

## Related

- [transform](transform.md)
