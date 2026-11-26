# <SkWindow backdrop>

> Sets the material behind the pop-out's transparent content.

Source: https://skathi.land/window-api/sk-window-backdrop/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow backdrop="mica" | "mica-alt" | "acrylic" | "transparent" | "none" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `backdrop` (optional) | `string` | The same names as `appWindow.backdrop`, synonyms included. Default: ``window.backdrop` from `sk.config.json``. |

## Behavior

- Live: a change on a mounted `<SkWindow>` applies to the open window, shortly after the change.
- An unknown name prints an advisory and keeps the default.
- The default is the startup backdrop, even after the app changes `appWindow.backdrop`. Removing the prop goes back to it.

## Examples

### A translucent quick-search window

```vue
<script setup lang="ts">
import { SkWindow } from "@skathi-native/runtime";
</script>

<template>
  <SkWindow title="Search" backdrop="acrylic" :bounds="{ width: 560, height: 64 }" :activate="true">
    <input class="query" placeholder="Search files" />
  </SkWindow>
</template>
```

## Limitations

- On macOS, the three materials draw the same blur.
- On Linux, the three materials draw an opaque fill.

## Related

- [appWindow.backdrop](backdrop.md)
- [window.backdrop](config-window-backdrop.md)
