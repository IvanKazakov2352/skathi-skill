# appWindow.chrome

> Describes the main window's title bar setup: who draws it, its height, the overlay buttons and the client area.

Source: https://skathi.land/window-api/chrome/

- Kind: Property (Title bar and chrome)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
readonly appWindow.chrome: {
  titleBarStyle: "default" | "hidden";
  displayMode: "standalone" | "window-controls-overlay" | "fullscreen";
  titleBarHeight: number;
  fallbackTitleBar: boolean;
  overlayVisible: boolean;
  hostControls: boolean;
  client: { width: number; height: number };
  contentInset: { left: number; top: number; right: number; bottom: number };
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `titleBarStyle` | `string` | The `titleBarStyle` the window opened with. |
| `displayMode` | `string` | The value `@media (display-mode)` matches. |
| `titleBarHeight` | `number` | The height of the title bar area, `0` whenever the area is not visible. |
| `fallbackTitleBar` | `boolean` | Whether the host's temporary strip is shown. |
| `overlayVisible` | `boolean` | Equals `navigator.windowControlsOverlay.visible`. |
| `hostControls` | `boolean` | Whether the host draws the caption buttons, so the app must not draw its own: the `titleBarOverlay` buttons, or on macOS the traffic lights while they are shown. |
| `client` | `object` | The client area in CSS px. |
| `contentInset` | `object` | How far host chrome, such as the temporary strip, insets the app: `innerWidth` is `client.width` minus the insets. |

## Behavior

- Each read returns a new object; compare its fields, not the object.
- It is reactive.

## Examples

### Draw window buttons only when the host does not

```vue
<script setup lang="ts">
import { appWindow } from "skathi:app";
</script>

<template>
  <header class="titlebar">
    <span class="title">{{ appWindow.title }}</span>
    <div v-if="!appWindow.chrome.hostControls" class="controls">
      <button class="min" />
      <button class="max" />
      <button class="close" />
    </div>
  </header>
</template>
```

## Edge cases

- `titleBarHeight` reads `0` in fullscreen, while minimized, with OS chrome, and while the temporary strip is shown. It is not the configured height.

## Related

- [window.titleBarStyle](config-window-title-bar-style.md)
- [navigator.windowControlsOverlay](window-controls-overlay.md)
- [appWindow.setTitleBarOverlay()](set-title-bar-overlay.md)
- [@media (display-mode)](display-mode.md)
