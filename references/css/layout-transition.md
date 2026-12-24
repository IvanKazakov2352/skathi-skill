# layout-transition

> Moves an element to the box a new layout gives it, instead of putting it there.

Source: https://skathi.land/css/layout-transition/

- Kind: Property (Transitions and animations)
- Status in Skathi: Supported since 0.15.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.15: Arrived in 0.15.0.
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.

## Behavior

- Not inherited. Layout is final at once and siblings do not reflow while the element moves: only the drawing is on its way, so a move costs no style or layout work per frame.
- Works for whatever moves the box: a keyed `v-for` or `each` that reorders, an item added or removed before it, a changed flex, grid or block layout, and another parent in the same update.
- A change during a move goes on from where the element is drawn, and `spring()` keeps its speed.
- A new size changes the box without stretching it: borders, radii, shadows and the clip follow the size on screen, while the content is already laid out for the final one.
- Scrolling is not a move, and an ancestor that moves takes the element along. A nested element with its own `layout-transition` moves relative to that ancestor.
- `getBoundingClientRect()` and hit testing report what is drawn, as they do for a `transform`. `offsetLeft`, `offsetWidth`, `clientWidth` and `ResizeObserver` report the layout.
- Moves an element to the box a new layout gives it.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.15.0 | The initial value: the element is drawn where layout puts it. |
| `<time> <timing-function>? <delay>?` | Supported | 0.15.0 | How the element gets there, as in `transition`: `300ms`, `300ms ease-out`, `400ms spring(0.3) 50ms`. The timing function is `ease` when left out. `spring(<mass> <stiffness> <damping>)` needs no time. |
| `300ms` | Supported | 0.15.0 |  |
| `300ms ease-out 100ms` | Supported | 0.15.0 |  |
| `400ms spring(0.3)` | Supported | 0.15.0 |  |
| `spring(1 170 26)` | Supported | 0.15.0 |  |

## Examples

### Let a list glide into its new order

The `:key` is what keeps an element with its item. Without it the text changes places and no element moves.

```vue
<script setup lang="ts">
import { ref } from "vue";

const tracks = ref(["Intro", "Verse", "Chorus", "Outro"]);
</script>

<template>
  <button @click="tracks = [...tracks].reverse()">Reverse</button>
  <ul>
    <li v-for="track in tracks" :key="track" class="track">{{ track }}</li>
  </ul>
</template>

<style scoped>
.track {
  layout-transition: 400ms spring(0.2);
}
</style>
```

### Grow a card without squeezing its text

The text is laid out for 420px at once, and `overflow: hidden` uncovers it as the card grows.

```css
.card {
  width: 200px;
  overflow: hidden;
  border-radius: 12px;
  layout-transition: 250ms ease-out;
}
.card.open {
  width: 420px;
}
```

### Turn it off on request

```css
@media (prefers-reduced-motion: reduce) {
  .track {
    layout-transition: none;
  }
}
```

## Edge cases

- While the window is resized, and for 150 ms after, elements follow the layout directly, so a page does not trail behind its window. A move that is already running keeps its distance to the new place.
- While a `transition` or `animation` changes the layout around the element, inside it or of the element itself, the element follows that motion frame by frame instead of chasing it. A panel that opens inside a card takes the card and the cards after it along; what the motion does not reach still moves on its own.
- Rows added above the view of a scroll container stay where they are when the same update corrects `scrollTop`.
- A box that a script changes on every frame, such as a pane under a dragged splitter, starts a new move each time and trails the pointer. Set `layout-transition: none` during the drag.
- Differences of up to one device pixel are applied at once.
- An element that a script inserts, measures and positions before the next frame appears at its final place.
- To know the final box right after a change, read `offsetLeft`, `offsetTop`, `offsetWidth` and `offsetHeight`: `getBoundingClientRect()` still reports where the element is drawn.
- Do not combine it with a View Transition on the same element: both would animate the move. Set `layout-transition: none` on an element that has a `view-transition-name`.
- Children without a `layout-transition` keep their final place in the box, so centred content moves with the box's origin and not with its growing centre.
- When the system asks for reduced motion, elements take their place at once, like transitions.

## Limitations

- An element that appears has no box to come from and does not move, also after `display: none`. One that is removed goes at once.
- Text and inline boxes inside a line do not move on their own; put the declaration on a block, flex item or grid item.
- It starts no transition events.

## Related

- [transition](transition.md)
- [spring()](function-spring.md)
- [View transitions](feature-view-transitions.md)
- [transform](transform.md)
