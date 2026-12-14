# animation-play-state

> Pauses or resumes an animation.

Source: https://skathi.land/css/animation-play-state/

- Kind: Property (Transitions and animations)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/animation-play-state

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `running` | Supported | 0.2.0 |  |
| `paused` | Supported | 0.2.0 |  |

## Examples

### Pause a sync spinner from a button

```vue
<script setup lang="ts">
import { ref } from "vue";

const syncing = ref(true);
</script>

<template>
  <button @click="syncing = !syncing">{{ syncing ? "Pause sync" : "Resume sync" }}</button>
  <div class="sync-icon" :style="{ animationPlayState: syncing ? 'running' : 'paused' }" />
</template>

<style scoped>
@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
.sync-icon {
  width: 16px;
  height: 16px;
  animation: spin 1s linear infinite;
}
</style>
```

## Edge cases

- Resuming continues from where the animation paused; the time spent paused does not count.
- A lone `animation-play-state` in an inline style or another rule pauses the animation the stylesheet declared instead of replacing it.

## Related

- [animation](animation.md)
