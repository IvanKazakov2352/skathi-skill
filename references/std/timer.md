# Timer

> A timer that can be paused and fires a `tick` event when its time is up, once or repeatedly.

Source: https://skathi.land/std/timer/

- Kind: Class (skathi:time)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { Timer } from "skathi:time";

class Timer extends EventTarget {
  constructor(time: number | TimeSpan, options?: { repeat?: boolean; });
  readonly running: boolean;
  /** Milliseconds until the next `tick`; it stands still while paused. */
  readonly remaining: number;
  /** Starts, or goes on after `pause()`. */
  start(): void;
  pause(): void;
  resume(): void;
  /** Stops and puts the full time back. */
  reset(): void;
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `time` | `number \| TimeSpan` | The time to the tick, in milliseconds or as a `TimeSpan`. 0 or more. |
| `options.repeat` (optional) | `boolean` | Keep firing every `time` after the first tick. Default: `false`. |

## Behavior

- A new timer is stopped. `start()` starts it, or goes on after `pause()`. `resume()` does the same as `start()`.
- `pause()` stops the timer and keeps the time left. `reset()` stops it and puts the full time back.
- `remaining` is the milliseconds to the next tick. It stands still while the timer is paused. `running` says whether the timer counts.
- `tick` is a plain `Event`, dispatched on the timer. A `Timer` is an `EventTarget`: listen with `addEventListener()`.
- Without `repeat`, the timer stops after its tick and has its full time again, so `start()` runs it once more. With `repeat`, it keeps firing until `pause()` or `reset()`.
- A `Timer` runs on the host's event loop, not on frames, so it fires in a hidden window, where `requestAnimationFrame()` does not.

## Examples

### Autosave that the user can pause

```vue
<script setup lang="ts">
import { onUnmounted, ref } from "vue";
import { Timer, TimeSpan } from "skathi:time";

const emit = defineEmits<{ save: [] }>();

const autosave = new Timer(TimeSpan.fromSeconds(30), { repeat: true });
const paused = ref(false);

autosave.addEventListener("tick", () => emit("save"));
autosave.start();
onUnmounted(() => autosave.reset());

function toggle() {
  paused.value = !paused.value;
  if (paused.value) autosave.pause();
  else autosave.resume();
}
</script>

<template>
  <button @click="toggle">{{ paused ? "Resume autosave" : "Pause autosave" }}</button>
</template>
```

### Hide a notice after five seconds, but not while the pointer is over it

```ts
import { Timer } from "skathi:time";

export function autoHide(notice: HTMLElement): void {
  const timer = new Timer(5_000);
  timer.addEventListener("tick", () => notice.remove());
  notice.addEventListener("pointerenter", () => timer.pause());
  notice.addEventListener("pointerleave", () => timer.resume());
  timer.start();
}
```

## Edge cases

- The constructor throws a `RangeError` when the time is negative or not a finite time.
- `start()` on a running timer and `pause()` on a stopped one do nothing.

## Related

- [TimeSpan](time-span.md)
- [Stopwatch](stopwatch.md)
- [RateLimiter](rate-limiter.md)
- [sleep()](sleep.md)
