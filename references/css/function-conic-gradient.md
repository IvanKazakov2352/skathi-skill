# conic-gradient()

> Creates an image of colors that rotate around a center point.

Source: https://skathi.land/css/function-conic-gradient/

- Kind: Function (Backgrounds and borders)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/gradient/conic-gradient

## Behavior

- Color hints and two-position color stops are supported.
- Choose `in srgb`, `srgb-linear`, `lab`, `oklab`, `lch`, `oklch`, `hsl` or `hwb`. Polar spaces take `shorter hue`, `longer hue`, `increasing hue` or `decreasing hue`.

## Examples

### Draw a circular progress indicator

```vue
<script setup lang="ts">
defineProps<{ percent: number }>();
</script>

<template>
  <div class="ring" :style="{ '--done': percent + '%' }" />
</template>

<style scoped>
.ring {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: conic-gradient(#22c55e var(--done), #27272a var(--done));
}
</style>
```

### Paint a color wheel for a picker

```css
.hue-wheel {
  width: 160px;
  height: 160px;
  border-radius: 50%;
  background: conic-gradient(from 90deg, red, yellow, lime, cyan, blue, magenta, red);
}
```

## Related

- [linear-gradient()](function-linear-gradient.md)
- [radial-gradient()](function-radial-gradient.md)
- [repeating-linear-gradient()](function-repeating-linear-gradient.md)
- [repeating-radial-gradient()](function-repeating-radial-gradient.md)
- [repeating-conic-gradient()](function-repeating-conic-gradient.md)
- [mesh-gradient()](function-mesh-gradient.md)
