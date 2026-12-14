# d

> Sets the path data of an SVG `<path>`.

Source: https://skathi.land/css/d/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/d

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `path("M0 0L10 10")` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Examples

### Instead: redraw a sparkline from data

```vue
<script setup lang="ts">
import { computed } from "vue";

const props = defineProps<{ values: number[] }>();
const path = computed(() =>
  props.values.map((v, i) => (i === 0 ? "M" : "L") + i * 10 + " " + (30 - v)).join(" "),
);
</script>

<template>
  <svg viewBox="0 0 200 30" width="200" height="30">
    <path :d="path" fill="none" stroke="#34c759" stroke-width="2" />
  </svg>
</template>
```

## Edge cases

- In an app stylesheet, `d` has no effect and `sk dev` prints an advisory. `CSS.supports("d", "path("M0 0L10 10")")` returns `false`.

## Instead

Set the SVG attribute with path data, such as `d="M0 0L10 10"`.
