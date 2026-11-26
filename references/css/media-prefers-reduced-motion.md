# @media (prefers-reduced-motion)

> Tests whether the user asked for less motion.

Source: https://skathi.land/css/media-prefers-reduced-motion/

- Kind: Media feature (Media features)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion

## Behavior

- Follows the system settings.

## Examples

### Stop auto-advancing a carousel

Motion driven from script is yours to stop; CSS motion is handled for you, as the edge cases below describe.

```vue
<script setup lang="ts">
import { onMounted, onUnmounted, ref } from "vue";

const slide = ref(0);
const reduce = matchMedia("(prefers-reduced-motion: reduce)");
let timer: ReturnType<typeof setInterval> | undefined;

function schedule() {
  clearInterval(timer);
  if (!reduce.matches) timer = setInterval(() => (slide.value = (slide.value + 1) % 4), 5000);
}

onMounted(() => {
  schedule();
  reduce.addEventListener("change", schedule);
});
onUnmounted(() => {
  clearInterval(timer);
  reduce.removeEventListener("change", schedule);
});
</script>

<template>
  <div class="carousel">Slide {{ slide + 1 }} of 4</div>
</template>
```

### Jump instead of scrolling smoothly

```css
.message-list {
  scroll-behavior: smooth;
}

@media (prefers-reduced-motion: reduce) {
  .message-list {
    scroll-behavior: auto;
  }
}
```

## Edge cases

- While the system asks for less motion, Skathi jumps every CSS transition to its end value and does not run `@keyframes` animations, whether or not your stylesheet has this query.
- Turning the setting on while an animation runs cancels it and fires `animationcancel`.
- The bare `(prefers-reduced-motion)` matches only when the setting is `reduce`.
