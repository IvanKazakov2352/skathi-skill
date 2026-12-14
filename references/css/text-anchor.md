# text-anchor

> Aligns SVG text to its start, middle or end point.

Source: https://skathi.land/css/text-anchor/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-anchor

## Behavior

- The SVG renderer reads this property from the element's inline style or a stylesheet inside the SVG. An app stylesheet cannot set it.
- The SVG presentation attribute `text-anchor` also works.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `middle` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Instead: center a gauge's value label

```vue
<script setup lang="ts">
defineProps<{ percent: number }>();
</script>

<template>
  <svg viewBox="0 0 80 80" width="80" height="80">
    <text x="40" y="46" text-anchor="middle" font-size="18" fill="currentColor">{{ percent }}%</text>
  </svg>
</template>
```

## Edge cases

- In an app stylesheet, `text-anchor` has no effect and `sk dev` prints an advisory. `CSS.supports("text-anchor", "middle")` returns `false`.
