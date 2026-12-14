# animation-delay

> Sets how long to wait before an animation starts.

Source: https://skathi.land/css/animation-delay/

- Kind: Property (Transitions and animations)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/animation-delay

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `negative values` | Supported | 0.3.0 | The animation starts part-way through. |
| `1s` | Supported | 0.2.0 |  |
| `-1s` | Supported | 0.2.0 |  |

## Examples

### Stagger list items as they enter

`backwards` holds each row at the `from` keyframe while it waits, so later rows do not show before their turn.

```vue
<script setup lang="ts">
defineProps<{ results: { id: string; title: string }[] }>();
</script>

<template>
  <ul class="results">
    <li v-for="(result, i) in results" :key="result.id" class="result" :style="{ animationDelay: i * 40 + 'ms' }">
      {{ result.title }}
    </li>
  </ul>
</template>

<style scoped>
@keyframes fade-up {
  from {
    opacity: 0;
    transform: translateY(6px);
  }
}
.result {
  animation: fade-up 200ms ease-out backwards;
}
</style>
```

## Edge cases

- `animationstart` fires when the delay ends, not when the animation is applied.
- `elapsedTime` on `animationstart`, `animationend` and `animationcancel` excludes the delay.

## Related

- [animation](animation.md)
- [transition-delay](transition-delay.md)
