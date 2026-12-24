# spring()

> Moves a value like a damped spring, which keeps its speed when the target changes.

Source: https://skathi.land/css/function-spring/

- Kind: Function (Transitions and animations)
- Status in Skathi: Supported since 0.15.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.15: Arrived in 0.15.0.
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.

## Behavior

- `spring()` arrives without passing the target. `spring(0.3)` takes a bounce, from 0 to below 1. `spring(1 170 26)` takes a mass, a stiffness and a damping, and the duration follows from them.
- With no argument or a bounce, the declared duration is the perceived one: the value is about there after it, and the rest is settling. The transition ends, and fires `transitionend`, when what is left cannot be seen: a tenth of a device pixel for a length.
- A transition with a `spring()` that is interrupted continues from the value on screen at the speed it has, for each property and each part of it: `x` and `y` of a transform, the channels of a colour, every length of a shadow.
- Works wherever a timing function does: `transition`, `animation`, `@keyframes` and `element.animate()`.

## Examples

### Open and close a panel that can change its mind

Clicking again halfway turns the panel around smoothly: it slows down, stops and comes back instead of starting from a standstill.

```vue
<script setup lang="ts">
import { ref } from "vue";

const open = ref(false);
</script>

<template>
  <button @click="open = !open">Details</button>
  <aside class="panel" :class="{ open }">Details</aside>
</template>

<style scoped>
.panel {
  width: 280px;
  transform: translateX(-280px);
  transition: transform 400ms spring();
}
.panel.open {
  transform: translateX(0px);
}
</style>
```

### Let a badge bounce and turn the motion off on request

```css
.badge {
  transform: scale(0);
  transition: transform 300ms spring(0.4);
}
.badge.shown {
  transform: scale(1);
}
@media (prefers-reduced-motion: reduce) {
  .badge {
    transition: none;
  }
}
```

### Give a spring by its mass, stiffness and damping

The duration follows from the spring, so none is written, and one that is written is ignored.

```css
.sheet {
  transition: transform spring(1 170 26);
}
```

## Edge cases

- `spring()` with a duration of `0s`, or without one, changes the value at once, like any other timing function. Only `spring(<mass> <stiffness> <damping>)` needs no duration.
- A `spring()` that interrupts a transition with another timing function takes over the speed that curve had at that moment. The other way round, a `cubic-bezier()` starts from the value on screen at its own speed.
- A new target with a `transition-delay` starts from rest, since the value stands still during the delay. A changed `transition-duration` or spring applies from the next change of the value.
- A bounce passes the target where the property allows it. Opacity, colour channels, sizes, padding, border widths and radii stop at the end of their range.
- `animation: slide 400ms spring(0.3)` and `element.animate(…, { duration: 400, easing: "spring(0.3)" })` run each iteration until the spring settles, so it lasts longer than 400 ms, and `getComputedTiming().duration` is that longer time. On a single keyframe, the spring settles within the time to the next one.
- `transitionend` reports the time the spring took as `elapsedTime`. A spring that would ring for longer than a minute ends there.
- A bounce of 1 or more, a mass, stiffness or damping of 0 or less and numbers separated by commas make the declaration invalid, with an advisory in `sk dev` and `sk check`.

## Related

- [Easing functions](easing-functions.md)
- [transition](transition.md)
- [transition-timing-function](transition-timing-function.md)
- [animation-timing-function](animation-timing-function.md)
