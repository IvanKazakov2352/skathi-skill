# setTimeout

> Runs a function once after a delay.

Source: https://skathi.land/web-platform/set-timeout/

- Kind: Function (Language and scheduling)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/setTimeout

## Syntax

```ts
setTimeout(fn: () => void, ms?: number): number
```

## Examples

### Hide a toast after a few seconds

Clearing the previous timer first restarts the countdown when a second toast arrives.

```vue
<script setup lang="ts">
import { onBeforeUnmount, ref } from "vue";

const message = ref("");
let hideTimer = 0;

function showToast(text: string) {
  message.value = text;
  clearTimeout(hideTimer);
  hideTimer = setTimeout(() => (message.value = ""), 4000);
}

onBeforeUnmount(() => clearTimeout(hideTimer));
defineExpose({ showToast });
</script>

<template>
  <div v-if="message" class="toast">{{ message }}</div>
</template>
```

### Debounce a search field

Arguments after the delay are passed to the callback.

```ts
let pending = 0;

export function onSearchInput(query: string, run: (q: string) => void) {
  clearTimeout(pending);
  pending = setTimeout(run, 250, query.trim());
}
```

## Edge cases

- A delay that is not a number, such as the string `"250"`, counts as `0`; a browser converts it to a number first. A negative delay also counts as `0`.
- A timeout scheduled from inside a timer callback never runs in the same pump, even with a delay of `0`; it waits for the next one.
- Clearing a timer from an earlier callback in the same pump stops it, even when it was already due.
- While the window is minimized or hidden, timers keep running on a background tick of 100 ms, so a due timer fires at most about 100 ms late.
- An exception thrown in the callback goes to the host's error log (`[js uncaught]`); it does not dispatch `error` at the window.

## Related

- [setInterval](set-interval.md)
- [queueMicrotask](queue-microtask.md)
