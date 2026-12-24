# defineWindow()

> Sets the main window's run-time options from JS: title, backdrop, theme, always on top and the title bar overlay.

Source: https://skathi.land/window-api/define-window/

- Kind: Function (Startup configuration)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
import { defineWindow } from "@skathi-native/runtime";

defineWindow(options: { title?: string; backdrop?: string; theme?: string; alwaysOnTop?: boolean; hdrOutput?: boolean; corner?: string | number; visibleOnAllWorkspaces?: boolean; opacity?: number; titleBarHeight?: number; titleBarOverlay?: boolean | object }): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `options.title` (optional) | `string` | Sets `document.title`. |
| `options.backdrop` (optional) | `string` | Sets `appWindow.backdrop`. |
| `options.theme` (optional) | `string` | Sets `appWindow.theme`. |
| `options.alwaysOnTop` (optional) | `boolean` | Sets `appWindow.alwaysOnTop`. |
| `options.hdrOutput` (optional) | `boolean` | Sets `appWindow.hdrOutput`. |
| `options.corner` (optional) | `string \| number` | Sets `appWindow.corner`. |
| `options.titleBarHeight` (optional) | `number` | Sets the height of the title bar area and keeps the overlay as it is. |
| `options.titleBarOverlay` (optional) | `boolean \| { height?, color?, symbolColor? }` | Calls `appWindow.setTitleBarOverlay()`. |

Returns: `undefined`.

## Behavior

- It runs when the app's code runs, after the window exists. Each key goes through the same setter as the matching `appWindow` property, so each has that property's platform support.
- `frame` and `titleBarStyle` print an advisory that they need a different window style. `width`, `height`, `minWidth`, `minHeight`, `resizable`, `minimizable`, `maximizable`, `titleBarFallback` and `focus` print an advisory that they are creation-time only. Any other key prints an advisory that lists the accepted keys.
- `null` or a value that is not an object does nothing.

## Examples

### Set the window up from the app's entry module

```ts
import { createApp } from "vue";
import { defineWindow } from "@skathi-native/runtime";
import App from "./App.vue";

defineWindow({
  title: "Ledger",
  backdrop: "mica-alt",
  titleBarOverlay: { height: 40, color: "#00000000", symbolColor: "#1f1f1f" },
});

createApp(App).mount("#app");
```

## Limitations

- On macOS and Linux, `backdrop` falls back as described under `appWindow.backdrop`, and on Linux `theme` as under `appWindow.theme`. On macOS, `titleBarOverlay` is ignored.
- On Linux under Wayland, `alwaysOnTop` prints an advisory and does nothing.

## Related

- [window](config-window.md)
- [appWindow](app-window.md)
- [appWindow.setTitleBarOverlay()](set-title-bar-overlay.md)
- [appWindow.backdrop](backdrop.md)
