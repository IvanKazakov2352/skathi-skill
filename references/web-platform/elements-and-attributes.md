# Elements and attributes

> The document tree: elements, their attributes and the methods to create, find and change them.

Source: https://skathi.land/web-platform/elements-and-attributes/

- Kind: API (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Element

## Behavior

- The DOM is Skathi's element tree, rendered natively.

## Examples

### Handle clicks for a whole list with one listener

```vue
<script setup lang="ts">
defineProps<{ files: { id: string; name: string }[] }>();
const emit = defineEmits<{ open: [id: string] }>();

function onClick(e: MouseEvent) {
  const row = (e.target as HTMLElement).closest<HTMLElement>("[data-file-id]");
  if (row) emit("open", row.dataset.fileId!);
}
</script>

<template>
  <ul class="file-list" @click="onClick">
    <li v-for="file in files" :key="file.id" :data-file-id="file.id">{{ file.name }}</li>
  </ul>
</template>
```

### Toggle an expanded state on a disclosure button

```ts
export function toggleSection(button: HTMLButtonElement) {
  const open = button.getAttribute("aria-expanded") !== "true";
  button.setAttribute("aria-expanded", String(open));
  button.classList.toggle("is-open", open);
  const panel = document.getElementById(button.getAttribute("aria-controls")!);
  panel?.toggleAttribute("hidden", !open);
}
```

## Edge cases

- `querySelector`, `closest` and `matches` with a selector the engine cannot run, such as `:has()` or a pseudo-element, match nothing and log an advisory instead of throwing.
- `getBoundingClientRect()` is where the box was drawn, including `transform`s on it and its ancestors; `offsetWidth` and `clientWidth` are the layout box before transforms.
- For an element that was already painted, these reads answer from the last drawn frame and do not force a layout: right after a change in the same handler they still give the old size. Read in `requestAnimationFrame` or a `ResizeObserver` callback to see the new one.
- An element mounted during a mouse or keyboard event has no size yet: its rect reads `0` and `sk dev` logs an advisory. Measure it in `requestAnimationFrame` or a `ResizeObserver` callback.

## Related

- [getComputedStyle](get-computed-style.md)
- [elementFromPoint](element-from-point.md)
- [scrollIntoView](scroll-into-view.md)
