# appWindow.close()

> Closes the main window and quits the app, without asking `close-requested`.

Source: https://skathi.land/window-api/close/

- Kind: Method (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.close(): void
```

Returns: `undefined`.

## Behavior

- It dispatches `pagehide` on `window` at once, then hides every window of the app, closes the pop-outs and quits.
- `close-requested` and `beforeunload` are not dispatched. Call it after the app has asked the user in its own `close-requested` handler.
- A second call does nothing.
- The same function as `window.close()`.

## Examples

### Ask before closing with unsaved changes

```vue
<script setup lang="ts">
import { onMounted, ref } from "vue";
import { appWindow } from "skathi:app";

const props = defineProps<{ dirty: boolean }>();
const asking = ref(false);

onMounted(() =>
  appWindow.addEventListener("close-requested", (e) => {
    if (!props.dirty) return;
    e.preventDefault();
    asking.value = true;
  }),
);
</script>

<template>
  <div v-if="asking" class="dialog" role="dialog">
    <p>Discard your unsaved changes?</p>
    <button @click="appWindow.close()">Discard</button>
    <button @click="asking = false">Keep editing</button>
  </div>
</template>
```

## Edge cases

- It closes the app, not only the window: there is no way to close the main window and keep a pop-out open.
- A file dialog that the window owns closes first, which delays the close by about 100 ms.

## Related

- [close-requested](event-close-requested.md)
- [pagehide](event-pagehide.md)
- [window.close()](window-close.md)
- [appWindow.hide()](hide.md)
