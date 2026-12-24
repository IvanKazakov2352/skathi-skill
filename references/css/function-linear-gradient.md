# linear-gradient()

> Creates an image of colors that transition along a straight line.

Source: https://skathi.land/css/function-linear-gradient/

- Kind: Function (Backgrounds and borders)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/gradient/linear-gradient

## Behavior

- Color hints and two-position color stops are supported.
- Choose `in srgb`, `srgb-linear`, `lab`, `oklab`, `lch`, `oklch`, `hsl` or `hwb`. Polar spaces take `shorter hue`, `longer hue`, `increasing hue` or `decreasing hue`.

## Examples

### Fade a header into the content below it

```css
.page-header {
  height: 96px;
  background: linear-gradient(to bottom, #111827, rgb(17 24 39 / 0));
}
```

### Draw a two-tone progress track with hard stops

Two stops at the same position make a sharp edge instead of a blend.

```vue
<script setup lang="ts">
defineProps<{ percent: number }>();
</script>

<template>
  <div class="track" :style="{ '--done': percent + '%' }" />
</template>

<style scoped>
.track {
  height: 6px;
  border-radius: 3px;
  background: linear-gradient(90deg, #3b82f6 var(--done), #e5e7eb var(--done));
}
</style>
```

## Edge cases

- A stop list longer than one GPU draw takes is split into bands, so there is no cap on the number of stops.
- A stop whose color does not resolve, such as a system color, leaves the whole gradient layer unpainted.

## Related

- [radial-gradient()](function-radial-gradient.md)
- [conic-gradient()](function-conic-gradient.md)
- [repeating-linear-gradient()](function-repeating-linear-gradient.md)
- [repeating-radial-gradient()](function-repeating-radial-gradient.md)
- [repeating-conic-gradient()](function-repeating-conic-gradient.md)
- [mesh-gradient()](function-mesh-gradient.md)
