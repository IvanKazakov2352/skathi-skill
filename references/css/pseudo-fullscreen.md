# :fullscreen

> Matches the element that is in fullscreen mode.

Source: https://skathi.land/css/pseudo-fullscreen/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:fullscreen

## Examples

### Restyle a video player in fullscreen

```vue
<script setup lang="ts">
import { ref } from "vue";
const player = ref<HTMLElement | null>(null);
function toggleFullscreen() {
  if (document.fullscreenElement) document.exitFullscreen();
  else player.value?.requestFullscreen();
}
</script>

<template>
  <div ref="player" class="player">
    <video class="video" src="./intro.mp4" />
    <button class="controls" @click="toggleFullscreen">Fullscreen</button>
  </div>
</template>

<style scoped>
.player {
  border-radius: 8px;
}
.player:fullscreen {
  border-radius: 0;
  background-color: #000000;
}
</style>
```

## Edge cases

- The engine sizes the fullscreen element to fill the window after the cascade, so `width`, `height`, `margin`, `inset`, `flex` and `transform` from your rules do not apply to it while it is fullscreen.
- The element is not moved in the DOM, so selectors such as `.app .player` keep matching it.
- One element matches at a time: requesting fullscreen on another element moves the match to it.
