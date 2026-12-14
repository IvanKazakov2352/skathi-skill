# stroke-dashoffset

> Sets where the dash pattern of an SVG outline starts.

Source: https://skathi.land/css/stroke-dashoffset/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/stroke-dashoffset

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0` | Supported | 0.2.0 |  |
| `2` | Supported | 0.2.0 |  |

## Examples

### Fill a circular progress ring

113 is the circle's circumference; the inline style beats the stylesheet rule.

```vue
<script setup lang="ts">
import { computed } from "vue";

const props = defineProps<{ progress: number }>();
const offset = computed(() => String(113 * (1 - props.progress)));
</script>

<template>
  <svg class="ring" viewBox="0 0 40 40" width="40" height="40">
    <circle cx="20" cy="20" r="18" stroke="#ffffff1f" />
    <circle class="value" cx="20" cy="20" r="18" :style="{ strokeDashoffset: offset }" />
  </svg>
</template>

<style>
.ring circle {
  fill: none;
  stroke-width: 4;
}
.value {
  stroke: #7aa2ff;
  stroke-dasharray: 113;
}
</style>
```

## Edge cases

- `stroke-dashoffset` does not animate: a transition on it jumps, so drive a moving ring from state.

## Limitations

- Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead.

## Related

- [stroke](stroke.md)
