# transition

> Animates changes of property values over time, setting every transition property in one declaration.

Source: https://skathi.land/css/transition/

- Kind: Shorthand (Transitions and animations)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/transition

## Behavior

- Interrupted transitions retarget from the value on screen. With `spring()` they also keep its speed.
- `linear()` easing is not parsed.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `composed with var()` | Supported | 0.6.0 | The shorthand and longhands resolve custom properties on each element. |
| `opacity 1s ease` | Supported | 0.2.0 |  |
| `opacity 1s spring()` | Supported | 0.2.0 |  |
| `display 1s allow-discrete` | Supported | 0.2.0 |  |
| `none` | Supported | 0.2.0 |  |
| `opacity 1s linear(0, 1)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Slide a sidebar open from a toggle

```vue
<script setup lang="ts">
import { ref } from "vue";

const expanded = ref(false);
</script>

<template>
  <nav class="sidebar" :class="{ expanded }">
    <button class="toggle" @click="expanded = !expanded">Menu</button>
  </nav>
</template>

<style scoped>
.sidebar {
  width: 56px;
  background-color: #202124;
  transition: width 200ms ease-in-out, background-color 200ms ease-in-out;
}
.sidebar.expanded {
  width: 240px;
  background-color: #303134;
}
</style>
```

### Expand an accordion panel

This rule animates between two pixel limits. To animate `height` from a length to `auto`, set `interpolate-size: allow-keywords`.

```css
.panel-body {
  max-height: 0px;
  padding: 0px 16px;
  overflow: hidden;
  transition: max-height 250ms ease-out, padding 250ms ease-out;
}
.panel[data-open] .panel-body {
  max-height: 320px;
  padding: 12px 16px;
}
```

### Lift a card on hover

The `transition` sits on the base rule; the `:hover` rule only changes the values.

```css
.card {
  transform: translateY(0px);
  background-color: #ffffff;
  transition: transform 150ms ease-out, background-color 150ms ease-out;
}
.card:hover {
  transform: translateY(-2px);
  background-color: #f8f9fa;
}
```

## Edge cases

- `transition: opacity var(--duration) linear` and transition longhands use the custom properties computed for each element.
- Declare `transition` on the base rule. A `transition` inside a `:hover`, `:focus` or other state rule is ignored, with an advisory in `sk dev`.
- An element's first style never transitions: a node mounted with a `transition` starts at its declared values. Change a class or a style after mount to animate.
- With the default `interpolate-size: numeric-only`, a change between a length and `auto` snaps. Set `interpolate-size: allow-keywords` to animate it.
- A change from a pixel width to a percentage snaps with an advisory. A change between pixel and rem endpoints also snaps if they retain different units and both are nonzero.
- A property outside the animated set, such as `filter` or `box-shadow`, snaps; naming it in `transition` gives an advisory.
- When the OS asks for reduced motion, every transition snaps to its end value and no `transitionend` fires.

## Related

- [transition-property](transition-property.md)
- [transition-duration](transition-duration.md)
- [transition-timing-function](transition-timing-function.md)
- [transition-delay](transition-delay.md)
- [transition-behavior](transition-behavior.md)
