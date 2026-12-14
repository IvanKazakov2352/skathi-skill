# window.open

> Opens a URL in a new browsing context.

Source: https://skathi.land/web-platform/window-open/

- Kind: Method (DOM and events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/Window/open

## Syntax

```ts
window.open(url?: string, target?: string, features?: string): null
```

## Behavior

- Opens external URLs in the system browser.

## Examples

### Open a help page in the system browser

```vue
<script setup lang="ts">
const openHelp = () => window.open("https://docs.example.com/shortcuts", "_blank");
</script>

<template>
  <button class="help" @click="openHelp">Keyboard shortcuts</button>
</template>
```

### Instead: open a second window of your own

```vue
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";
import Palette from "./Palette.vue";

const showPalette = ref(false);
</script>

<template>
  <button @click="showPalette = true">Palette</button>
  <SkWindow v-if="showPalette" title="Palette" :bounds="{ width: 320 }" @close="showPalette = false">
    <Palette />
  </SkWindow>
</template>
```

## Edge cases

- For an `http:`, `https:` or `mailto:` URL it returns `null`, as with `noopener`, so there is no window object to script.
- Other schemes, such as `file:` or a custom protocol, are refused with an advisory; open a URL your app trusts with `appShell.openExternal(url)`.

## Instead

A second window is `<SkWindow>`.
