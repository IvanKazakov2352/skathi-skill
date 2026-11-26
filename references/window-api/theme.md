# appWindow.theme

> Forces the app's color scheme to light or dark, or hands it back to the system.

Source: https://skathi.land/window-api/theme/

- Kind: Property (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.theme: "system" | "light" | "dark"
```

## Behavior

- It drives `prefers-color-scheme` for the whole app, pop-outs included. On Windows it also sets the dark mode of every window, which tints Mica and the OS caption.
- On macOS it sets the appearance of every window, pop-outs included: the traffic lights, the window frame and the vibrancy of `backdrop` follow it. So do the panels, alerts and menus AppKit opens for the app, such as the file dialogs and the color panel.
- A forced theme stays when the OS theme changes.
- It starts at `window.theme` from `sk.config.json`, else `system`, on each launch, and is not saved; store the user's choice yourself.
- Names are case-sensitive: `Dark` prints an advisory and changes nothing.
- Like Electron's `nativeTheme.themeSource`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `system` | Supported | 0.2.0 | The default. Follows the OS setting. |
| `light` | Partial | 0.2.0 | Forces light. On Linux, only `prefers-color-scheme` follows. |
| `dark` | Partial | 0.2.0 | Forces dark. On Linux, only `prefers-color-scheme` follows. |

## Examples

### A theme setting that survives restarts

```vue
<script setup lang="ts">
import { appWindow } from "skathi:app";

appWindow.theme = localStorage.getItem("theme") ?? "system";

function pick(theme: string) {
  appWindow.theme = theme;
  localStorage.setItem("theme", theme);
}
</script>

<template>
  <div role="radiogroup" class="theme-picker">
    <button v-for="t in ['system', 'light', 'dark']" :key="t" :aria-pressed="appWindow.theme === t" @click="pick(t)">
      {{ t }}
    </button>
  </div>
</template>
```

## Edge cases

- There is no `themechange` event. Listen to `matchMedia("(prefers-color-scheme: dark)")` instead.

## Limitations

- On Linux, only `prefers-color-scheme` follows; nothing the OS draws changes.

## Related

- [window.matchMedia()](match-media.md)
- [appWindow.backdrop](backdrop.md)
- [change (MediaQueryList)](event-change.md)
- [window.theme](config-window-theme.md)
