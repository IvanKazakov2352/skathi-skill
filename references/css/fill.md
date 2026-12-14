# fill

> Sets the paint used to fill an SVG shape or text.

Source: https://skathi.land/css/fill/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/fill

## Behavior

- Colors and `none` are supported.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `red` | Supported | 0.2.0 |  |

## Examples

### Tint an icon with the text color

The hover changes `color`, which a `currentColor` fill follows; a `fill` in the `:hover` rule would not apply.

```vue
<template>
  <button class="icon-button">
    <svg viewBox="0 0 24 24" width="16" height="16">
      <path d="M12 2l3 7h7l-5.5 4.5 2 7.5-6.5-4-6.5 4 2-7.5L2 9h7z" />
    </svg>
    Favorite
  </button>
</template>

<style>
.icon-button {
  color: #9aa0a6;
}
.icon-button svg {
  fill: currentColor;
}
.icon-button:hover {
  color: #ffd166;
}
</style>
```

### Fill a star when an item is a favorite

```vue
<script setup lang="ts">
import { ref } from "vue";

const favorite = ref(false);
</script>

<template>
  <button class="favorite" @click="favorite = !favorite">
    <svg class="star" :class="{ on: favorite }" viewBox="0 0 24 24" width="18" height="18">
      <path d="M12 2l3 7h7l-5.5 4.5 2 7.5-6.5-4-6.5 4 2-7.5L2 9h7z" />
    </svg>
  </button>
</template>

<style>
.star {
  fill: none;
  stroke: #9aa0a6;
  stroke-width: 2;
}
.star.on {
  fill: #ffd166;
  stroke: #ffd166;
}
</style>
```

## Edge cases

- An icon whose painted parts all use `currentColor` follows `color` without being rasterized again, so a `color` change on hover is cheap.
- A `fill` set on the `<svg>` inherits into its shapes, but a shape's own `fill` attribute beats the inherited value.
- A CSS rule beats a `fill` attribute on the same element, and an inline `style` beats the rule.

## Limitations

- A `url(#…)` paint server from a CSS rule draws in `currentColor`.
- Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class, or use `fill: currentColor` and change `color` in the state rule.

## Related

- [stroke](stroke.md)
- [fill-opacity](fill-opacity.md)
- [fill-rule](fill-rule.md)
