# transition-delay

> Sets how long to wait before a transition starts.

Source: https://skathi.land/css/transition-delay/

- Kind: Property (Transitions and animations)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/transition-delay

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `negative values` | Supported | 0.3.0 | The transition starts part-way through. |
| `1s` | Supported | 0.2.0 |  |
| `-1s` | Supported | 0.2.0 |  |
| `calc(sibling-index() * 40ms)` | Supported | 0.2.0 |  |

## Examples

### Show a tooltip only after the pointer rests

The delay is on `.shown` only, so the tooltip waits before it appears and starts hiding at once.

```vue
<script setup lang="ts">
import { ref } from "vue";

const shown = ref(false);
</script>

<template>
  <span class="anchor" @mouseenter="shown = true" @mouseleave="shown = false">
    Sync status
    <span class="tooltip" :class="{ shown }">Last synced 2 minutes ago</span>
  </span>
</template>

<style scoped>
.tooltip {
  opacity: 0;
  transition: opacity 120ms ease-out;
}
.tooltip.shown {
  opacity: 1;
  transition-delay: 500ms;
}
</style>
```

## Edge cases

- The old value stays on screen during the delay. With a `0s` duration, it holds for the delay and then jumps to the end value.
- If the value changes back before the delay ends, nothing moves: the pending transition is dropped.

## Related

- [transition](transition.md)
- [animation-delay](animation-delay.md)
