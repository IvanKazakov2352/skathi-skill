# View Transitions

> Animates between two states of the document.

Source: https://skathi.land/web-platform/view-transitions/

- Kind: API (DOM and events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/Document/startViewTransition

## Examples

### Morph a card between grid and list layouts

Awaiting `nextTick()` makes the transition capture the state after Vue has patched the DOM.

```vue
<script setup lang="ts">
import { nextTick, ref } from "vue";

const layout = ref<"grid" | "list">("grid");

function switchLayout() {
  document.startViewTransition(async () => {
    layout.value = layout.value === "grid" ? "list" : "grid";
    await nextTick();
  });
}
</script>

<template>
  <button @click="switchLayout">Switch layout</button>
  <div :class="layout"><div class="hero-card">Featured</div></div>
</template>

<style>
.hero-card { view-transition-name: hero; }
::view-transition-group(*) { animation-duration: 0.3s; }
</style>
```

### Use a slower transition for one kind of change

Style it with `:active-view-transition-type(gallery)::view-transition-group(*)`.

```ts
export async function openGallery(showGallery: () => Promise<void>) {
  const transition = document.startViewTransition({ update: showGallery, types: ["gallery"] });
  await transition.finished;
}
```

## Edge cases

- The old state stays on screen until the update callback's promise settles.
- A second `startViewTransition` skips the first: the first's `ready` rejects with an `AbortError`, and both update callbacks still run.
- `skipTransition()` ends the animation at once and resolves `finished`.
- `document.activeViewTransition` is the running transition and `null` once it finishes.

## Limitations

- Same-document transitions only, in the main window.

## Related

- [Web Animations](web-animations.md)
