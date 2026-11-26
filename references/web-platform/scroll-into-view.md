# scrollIntoView

> Scrolls an element's ancestors so that the element is visible.

Source: https://skathi.land/web-platform/scroll-into-view/

- Kind: Method (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Element/scrollIntoView

## Behavior

- The DOM is Skathi's element tree, rendered natively.

## Examples

### Keep the keyboard-selected row visible

`block: "nearest"` leaves a row that is already visible where it is.

```vue
<script setup lang="ts">
import { nextTick, ref } from "vue";

const props = defineProps<{ items: string[] }>();
const selected = ref(0);

async function move(step: number) {
  selected.value = Math.max(0, Math.min(props.items.length - 1, selected.value + step));
  await nextTick();
  document.querySelector(".row.selected")?.scrollIntoView({ block: "nearest" });
}
</script>

<template>
  <div class="list" tabindex="0" @keydown.down.prevent="move(1)" @keydown.up.prevent="move(-1)">
    <div v-for="(item, i) in items" :key="item" class="row" :class="{ selected: i === selected }">{{ item }}</div>
  </div>
</template>
```

### Jump to a search match and center it

```ts
export function revealMatch(match: HTMLElement) {
  match.classList.add("highlight");
  match.scrollIntoView({ behavior: "smooth", block: "center" });
}
```

## Edge cases

- A row far below the fold that has never been painted still scrolls into place, because the whole document is laid out.
- `focus()` never scrolls, so call `scrollIntoView` after focusing an off-screen element.

## Related

- [Elements and attributes](elements-and-attributes.md)
- [getComputedStyle](get-computed-style.md)
- [elementFromPoint](element-from-point.md)
- [Smooth scrolling](smooth-scrolling.md)
