# window.close()

> Closes the main window and quits the app.

Source: https://skathi.land/window-api/window-close/

- Kind: Function (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/close

## Syntax

```ts
window.close(): void
```

Returns: `undefined`.

## Behavior

- The same function as `appWindow.close()`: `pagehide` fires, then the app quits without dispatching `close-requested`.
- There is no opener rule as in browsers: it always closes.

## Examples

### A Quit item in the app's own menu

```vue
<script setup lang="ts">
const emit = defineEmits<{ new: [] }>();
const quit = () => window.close();
</script>

<template>
  <menu class="file-menu">
    <li><button @click="emit('new')">New</button></li>
    <li><button @click="quit">Quit</button></li>
  </menu>
</template>
```

## Related

- [appWindow.close()](close.md)
- [pagehide](event-pagehide.md)
