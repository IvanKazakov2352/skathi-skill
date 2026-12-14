# appHotkeys.cancelCapture()

> Ends a running `captureOnce()`, which rejects with "hotkey capture cancelled".

Source: https://skathi.land/app-api/hotkeys-cancel-capture/

- Kind: Method (Global hotkeys)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
appHotkeys.cancelCapture(): void
```

Returns: `undefined`.

## Behavior

- The promise is rejected inside the call. With no capture running, it does nothing.

## Examples

### Stop recording when the settings panel closes

```vue
<script setup lang="ts">
import { onUnmounted } from "vue";
import { appHotkeys } from "skathi:app";

onUnmounted(() => appHotkeys.cancelCapture());
</script>

<template>
  <slot />
</template>
```

## Related

- [appHotkeys.captureOnce()](hotkeys-capture-once.md)
