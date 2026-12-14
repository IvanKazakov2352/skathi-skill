# setInterval

> Runs a function repeatedly at a fixed interval.

Source: https://skathi.land/web-platform/set-interval/

- Kind: Function (Language and scheduling)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/setInterval

## Syntax

```ts
setInterval(fn: () => void, ms?: number): number
```

## Examples

### Show a call's elapsed time

The label is computed from a start time, so a late tick never makes the clock drift.

```vue
<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from "vue";

const startedAt = Date.now();
const seconds = ref(0);
let ticker = 0;

onMounted(() => {
  ticker = setInterval(() => (seconds.value = Math.floor((Date.now() - startedAt) / 1000)), 1000);
});
onBeforeUnmount(() => clearInterval(ticker));

const label = computed(() => Math.floor(seconds.value / 60) + ":" + String(seconds.value % 60).padStart(2, "0"));
</script>

<template>
  <span class="call-timer">{{ label }}</span>
</template>
```

### Poll a sync endpoint until it reports done

```ts
export function waitForSync(jobId: string): Promise<void> {
  return new Promise((resolve, reject) => {
    const poll = setInterval(async () => {
      const res = await fetch("https://api.example.com/sync/" + jobId);
      const { state } = res.ok ? await res.json() : { state: "failed" };
      if (state === "pending") return;
      clearInterval(poll);
      if (state === "done") resolve();
      else reject(new Error("sync " + jobId + " " + state));
    }, 2000);
  });
}
```

## Edge cases

- Each interval fires at most once per pump and never fires twice to catch up on missed ticks; the next run is scheduled from the time the pump started plus the interval.
- A delay below 1 ms, including `0`, is raised to 1 ms.
- `clearInterval` inside the interval's own callback stops it; the interval is not rescheduled afterwards.
- `clearTimeout` and `clearInterval` both clear either kind of timer: timeouts and intervals share one id space, as in a browser.

## Related

- [setTimeout](set-timeout.md)
- [queueMicrotask](queue-microtask.md)
