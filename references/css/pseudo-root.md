# :root

> Matches the root element of the document.

Source: https://skathi.land/css/pseudo-root/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:root

## Examples

### Switch the theme from script

```vue
<script setup lang="ts">
import { ref, watchEffect } from "vue";
const dark = ref(true);
watchEffect(() => document.documentElement.classList.toggle("dark", dark.value));
</script>

<template>
  <button class="theme" @click="dark = !dark">Toggle theme</button>
</template>

<style>
:root {
  --bg: #ffffff;
  --fg: #1d1f23;
}
:root.dark {
  --bg: #16181c;
  --fg: #e6e8eb;
}
body {
  background-color: var(--bg);
  color: var(--fg);
}
</style>
```

## Edge cases

- `:root`, `html` and `body` are the same element, and `document.documentElement` and `document.body` both return it.
