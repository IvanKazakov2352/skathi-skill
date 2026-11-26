# @media (prefers-color-scheme)

> Tests whether the user prefers a light or dark color scheme.

Source: https://skathi.land/css/media-prefers-color-scheme/

- Kind: Media feature (Media features)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media/prefers-color-scheme

## Behavior

- Follows `appWindow.theme` when it is `light` or `dark`, and the system setting under `system`, the default.

## Examples

### Switch theme tokens with the system

```css
:root {
  --bg: #ffffff;
  --fg: #1d1f23;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #16181c;
    --fg: #e3e5e8;
  }
}

.app {
  background-color: var(--bg);
  color: var(--fg);
}
```

### Let the user pick light, dark or system

Setting `appWindow.theme` moves `prefers-color-scheme`, so the stylesheet above follows the choice.

```vue
<script setup lang="ts">
import { ref, watch } from "vue";
import { appWindow } from "skathi:app";

const theme = ref(appWindow.theme);
watch(theme, (value) => (appWindow.theme = value));
</script>

<template>
  <select v-model="theme" class="theme-picker">
    <option value="system">Match system</option>
    <option value="light">Light</option>
    <option value="dark">Dark</option>
  </select>
</template>
```

## Edge cases

- Changing `appWindow.theme` fires `change` on a `matchMedia("(prefers-color-scheme: dark)")` list.
- The bare `(prefers-color-scheme)` always matches.
- An unknown value, such as `no-preference`, drops the whole `@media` block with an advisory.

## Related

- [light-dark()](function-light-dark.md)
- [color-scheme](color-scheme.md)
