# text-transition

> Rolls the digits of a number to their new value when the text changes.

Source: https://skathi.land/css/text-transition/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.15.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.15: Arrived in 0.15.0.
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.

## Behavior

- Not inherited: put it on the element that holds the text. Digits roll up when the number grows and down when it falls; characters that stay only move to their new place.
- Digits are matched by place value, so `99` to `100` adds a digit on the left. Group separators, decimal marks, signs, currencies, percent signs, units such as `K` and `MB`, times such as `09:59`, several numbers in one text and the digits of other scripts are understood.
- The new text is there at once for the DOM, selection, copying, assistive technology and layout. Only the drawing is on its way, so a roll costs no style or layout work per frame.
- The element takes its new size at once. Its glyphs, and the boxes and text beside it in the same line of its parent, glide to their new places; boxes further out take theirs at once.
- A change during a roll goes on from what is on screen, and `spring()` keeps its speed.
- Rolls the digits that change.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.15.0 | The initial value: a new text is shown at once. |
| `numeric <time> <timing-function>?` | Supported | 0.15.0 | How long a digit rolls and on what curve, as in `transition`: `numeric 300ms`, `numeric 300ms ease-out`, `numeric 400ms spring(0.2)`. The timing function is `ease` when left out. `spring(<mass> <stiffness> <damping>)` needs no time. |
| `numeric 300ms ease-out` | Supported | 0.15.0 |  |
| `numeric spring(0.2) 0.4s` | Supported | 0.15.0 |  |
| `numeric spring(1 170 26)` | Supported | 0.15.0 |  |

## Examples

### Roll a price to its new value

```vue
<script setup lang="ts">
import { computed, ref } from "vue";

const count = ref(1);
const total = computed(() => (count.value * 9.5).toLocaleString("en", { style: "currency", currency: "USD" }));
</script>

<template>
  <button @click="count++">Add one</button>
  <span class="total">{{ total }}</span>
</template>

<style scoped>
.total {
  font-variant-numeric: tabular-nums;
  text-transition: numeric 300ms ease-out;
}
</style>
```

### Roll a counter on a spring, unless motion is unwelcome

```css
.counter {
  text-transition: numeric 400ms spring(0.2);
}

@media (prefers-reduced-motion: reduce) {
  .counter {
    text-transition: none;
  }
}
```

## Edge cases

- `1,234` reads as the element's language writes numbers, taken from the nearest `lang`. Without one, it is the reading that keeps more digits in their places.
- Only the element's own text rolls. Child elements stay as they are and need a declaration of their own.
- A digit that rolls fades in and out within one line above and below its place and is not clipped to the element, unless the element or an ancestor hides its overflow.
- A value that changes faster than the transition runs, such as a counter tied to a pointer, keeps rolling at most two digits behind and shows the last one when it stops.
- A text that changed while its element was hidden or scrolled out of view does not roll when it comes back.
- A box beside the text that has its own `layout-transition` moves by that one.
- When the system asks for reduced motion, a new text is shown at once, like transitions.

## Limitations

- A text without a matching number, a text that wraps and a text cut with an ellipsis change at once.
- Digits of different widths move their neighbours. `font-variant-numeric: tabular-nums` keeps them still.
- It starts no transition events.

## Related

- [font-variant-numeric](font-variant-numeric.md)
- [layout-transition](layout-transition.md)
- [spring()](function-spring.md)
- [@media (prefers-reduced-motion)](media-prefers-reduced-motion.md)
