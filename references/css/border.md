# border

> Sets the width, style and color of an element's border, on all sides or one side.

Source: https://skathi.land/css/border/

- Kind: Shorthand (Backgrounds and borders)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/border

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `1px solid red` | Supported | 0.2.0 |  |
| `none` | Supported | 0.2.0 |  |

## Examples

### Separate panes with a hairline

```css
.sidebar {
  width: 240px;
  border-right: 1px solid #27272a;
}
.sidebar .section + .section {
  border-top: 1px solid #27272a;
}
```

### Ring the plan the user picks

```vue
<script setup lang="ts">
import { ref } from "vue";

const plans = ["Free", "Pro", "Team"];
const picked = ref("Pro");
</script>

<template>
  <div v-for="plan in plans" :key="plan" class="plan" :class="{ picked: plan === picked }" @click="picked = plan">
    {{ plan }}
  </div>
</template>

<style scoped>
.plan {
  padding: 16px;
  border: 1px solid #3f3f46;
  border-radius: 12px;
}
.plan.picked {
  border: 2px solid #3b82f6;
}
</style>
```

## Edge cases

- Without a color, the border takes the element's `color`.
- `border-bottom: none` or `border-bottom: 0` removes only that side; the other sides keep their width.
- `transition: border` animates the color and the four widths.

## Related

- [border-width](border-width.md)
- [border-style](border-style.md)
- [border-color](border-color.md)
- [border-radius](border-radius.md)
