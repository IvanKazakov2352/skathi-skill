# appHotkeys.onFired()

> Calls a listener with the binding's `id` and `down` or `up` each time a global hotkey is pressed or released.

Source: https://skathi.land/app-api/hotkeys-on-fired/

- Kind: Method (Global hotkeys)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
appHotkeys.onFired(listener: (event: HotkeyEvent) => void): () => void

interface HotkeyEvent {
  readonly id: string;
  readonly phase: "down" | "up";
  readonly cancelled?: true;
}
```

Returns: A function that removes the listener. Calling it twice does nothing.

## Behavior

- `down` fires when the chord completes, `up` when one of its buttons is released.
- A synthetic `up` carries `cancelled: true` when a binding changes, capture starts, or the service interrupts a hold. Use it to stop a held action and skip actions that require a physical release.
- Every listener gets the same event object. A listener that throws is logged and the others still run.
- Events produced before a `setBindings()` that changed the set are dropped, except the `up` edges, so a held key is always released.
- In Svelte, return the unsubscribe function from `$effect`; in Vue, call it in `onUnmounted`.

## Examples

### A microphone indicator

```vue
<script setup lang="ts">
import { onUnmounted, ref } from "vue";
import { appHotkeys } from "skathi:app";

const talking = ref(false);
const stop = appHotkeys.onFired((event) => {
  if (event.id === "ptt") talking.value = event.phase === "down";
});
onUnmounted(stop);
</script>

<template>
  <span class="mic" :class="{ live: talking }">{{ talking ? "Talking" : "Muted" }}</span>
</template>
```

### The same in Svelte

```svelte
<script lang="ts">
  import { appHotkeys } from "skathi:app";

  let talking = $state(false);
  $effect(() =>
    appHotkeys.onFired((event) => {
      if (event.id === "ptt") talking = event.phase === "down";
    }),
  );
</script>

<span class="mic" class:live={talking}>{talking ? "Talking" : "Muted"}</span>
```

## Edge cases

- Not a function throws a `TypeError`. More than 1024 listeners at once throws an `Error`.
- A full reload removes every listener.

## Limitations

- On Linux, `available` is `false`: the hooks cannot start, `status().error` says so, and `captureOnce()` rejects with "hotkeys are not running".

## Related

- [appHotkeys.setBindings()](hotkeys-set-bindings.md)
- [appHotkeys](app-hotkeys.md)
