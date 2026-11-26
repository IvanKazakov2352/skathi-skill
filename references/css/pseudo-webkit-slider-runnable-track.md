# ::-webkit-slider-runnable-track

> Selects the track of a range input in WebKit and Blink browsers.

Source: https://skathi.land/css/pseudo-webkit-slider-runnable-track/

- Kind: Pseudo-element (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/::-webkit-slider-runnable-track

## Behavior

- Styles range and color inputs.

## Examples

### Paint a volume slider's filled part from its value

```vue
<script setup lang="ts">
import { ref } from "vue";
const volume = ref(60);
function onInput(event: Event) {
  volume.value = Number((event.target as HTMLInputElement).value);
}
</script>

<template>
  <input class="volume" type="range" min="0" max="100" :value="volume" :style="{ '--fill': volume + '%' }" @input="onInput" />
</template>

<style scoped>
.volume::-webkit-slider-runnable-track {
  height: 4px;
  border-radius: 2px;
  background: linear-gradient(90deg, #4c8dff var(--fill), #3a3f47 var(--fill));
}
</style>
```

## Edge cases

- Once a rule styles the track, the built-in accent fill left of the thumb is no longer drawn; paint the progress yourself, as in the example.
- The default track is 4px tall and gray, and it stays centered vertically whatever its `height`.
- `appearance: none` on the input removes the default track color and fill; the thumb keeps its accent color.
- Custom properties set on the input, inline or by a rule, resolve inside the part's rules.
