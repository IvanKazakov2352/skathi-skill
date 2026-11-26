# <SkWindow @focus>

> Fires when the pop-out becomes the active window.

Source: https://skathi.land/window-api/sk-window-event-focus/

- Kind: Event (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow @focus="() => void" />
```

## Behavior

- It arrives with the pop-out's next frame.
- In Svelte, it is the `onfocus` callback prop.

## Examples

### Highlight the palette while it is active

```vue
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";

const active = ref(false);
</script>

<template>
  <SkWindow title="Palette" @focus="active = true" @blur="active = false">
    <div class="palette" :class="{ active }"><slot /></div>
  </SkWindow>
</template>
```

## Related

- [<SkWindow @blur>](sk-window-event-blur.md)
- [focus](event-focus.md)
- [<SkWindow activate>](sk-window-activate.md)
