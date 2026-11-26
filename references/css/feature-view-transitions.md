# View transitions

> Animates between two states of a document by snapshotting the old and new views (`document.startViewTransition()`).

Source: https://skathi.land/css/feature-view-transitions/

- Kind: Feature (Transitions and animations)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/Document/startViewTransition

## Examples

### Cross-fade a theme switch

Awaiting `nextTick()` resolves the update callback after Vue has patched the DOM, so the new state is the one captured.

```vue
<script setup lang="ts">
import { nextTick, ref } from "vue";

const dark = ref(false);

function toggleTheme() {
  document.startViewTransition(async () => {
    dark.value = !dark.value;
    await nextTick();
  });
}
</script>

<template>
  <main class="app" :class="{ dark }">
    <button @click="toggleTheme">Toggle theme</button>
  </main>
</template>
```

### Focus the search field once the transition ends

```ts
async function openSearch(showSearch: () => Promise<void>) {
  const transition = document.startViewTransition(showSearch);
  await transition.finished;
  document.querySelector<HTMLInputElement>("#search")?.focus();
}
```

## Edge cases

- While a transition runs, an overlay covers the window and takes every pointer event; clicks reach the page again when it ends.
- Starting a second transition skips the first: its `ready` rejects with `AbortError`, its update still runs and its `finished` resolves.
- An update callback that throws or rejects rejects `updateCallbackDone`, `ready` and `finished` with its reason. One that has not settled after 4 seconds aborts the transition with a `TimeoutError`.
- While `document.hidden` is true, as in a minimized window, a transition is skipped at once: the update runs and `ready` rejects with `InvalidStateError`. Minimizing the window mid-transition skips it the same way.
- With reduced motion on, the transition captures both states and finishes without animating.

## Limitations

- Same-document view transitions only; `@view-transition` (cross-document) is not supported.

## Related

- [view-transition-name](view-transition-name.md)
- [::view-transition](pseudo-view-transition.md)
- [@view-transition](at-view-transition.md)
