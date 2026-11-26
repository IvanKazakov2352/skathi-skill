# appWindow.scaleFactor

> Reads how many device pixels make one CSS pixel on the main window's display.

Source: https://skathi.land/window-api/scale-factor/

- Kind: Property (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
readonly appWindow.scaleFactor: number
```

## Behavior

- It equals `devicePixelRatio`. It is `1` until the first frame.
- Moving the window to a display with another scale fires `resize` on `window` and `geometrychange`.
- It is reactive.

## Examples

### Show the display scale in a settings page

```vue
<script setup lang="ts">
import { appWindow } from "skathi:app";
</script>

<template>
  <p>Display scale: {{ Math.round(appWindow.scaleFactor * 100) }} %</p>
</template>
```

## Related

- [window.devicePixelRatio](device-pixel-ratio.md)
- [<SkWindow> scale](sk-window-scale.md)
- [resize](event-resize.md)
