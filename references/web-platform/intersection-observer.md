# IntersectionObserver

> Reports when an element enters or leaves the viewport or an ancestor.

Source: https://skathi.land/web-platform/intersection-observer/

- Kind: Interface (DOM and events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/IntersectionObserver
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/dom.rs)

## Syntax

```ts
interface IntersectionObserver {
    observe(target: Element): void;
    unobserve(target: Element): void;
    disconnect(): void;
}
new IntersectionObserver(callback: IntersectionObserverCallback): IntersectionObserver
```

## Additional instance members

| Kind | Members |
| --- | --- |
| Methods | `takeRecords` |

## Behavior

- Callbacks run after layout, before paint, as in a browser.

## Examples

### Load the next page when the list reaches its end

The scroll container is the `root`, so the sentinel counts as visible only inside it.

```vue
<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from "vue";

const emit = defineEmits<{ more: [] }>();
const scroller = ref<HTMLElement | null>(null);
const sentinel = ref<HTMLElement | null>(null);
let observer: IntersectionObserver | null = null;

onMounted(() => {
  observer = new IntersectionObserver(([e]) => e!.isIntersecting && emit("more"), {
    root: scroller.value,
    rootMargin: "200px",
  });
  observer.observe(sentinel.value!);
});
onBeforeUnmount(() => observer?.disconnect());
</script>

<template>
  <div ref="scroller" class="feed"><slot /><div ref="sentinel" /></div>
</template>
```

## Edge cases

- The first update after `observe()` always reports, intersecting or not.
- A `threshold` outside `0` to `1` throws a `RangeError`; a `root` that is not an element or a document throws a `TypeError`.
- Rectangles are where boxes were drawn, transforms included, as `getBoundingClientRect()` reports.

## Limitations

- Only the `root` clips: a target scrolled out of an inner scroll container but still inside the window reads as intersecting. Pass that container as `root`.

## Types

### IntersectionObserverCallback

```ts
type IntersectionObserverCallback = (entries: IntersectionObserverEntry[], observer: IntersectionObserver) => void;
```

## Related

- [ResizeObserver](resize-observer.md)
- [MutationObserver](mutation-observer.md)
