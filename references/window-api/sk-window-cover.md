# <SkWindow cover>

> Makes the pop-out a borderless window that covers a whole monitor, taskbar included.

Source: https://skathi.land/window-api/sk-window-cover/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: partial since 0.3.0, Linux: partial since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow cover="monitor" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `cover` (optional) | `"monitor"` | Covers the main window's monitor, or the one `monitor` names. |

## Behavior

- Creation-time: only the value at mount counts. To change it, close and reopen the window, for example with a `:key`, or `{#key}` in Svelte.
- `bounds` is ignored. The window cannot be minimized.
- It waits hidden and is sized to the monitor each time it is shown.
- It counts as fullscreen for `requestFullscreen()` inside it.
- An unknown value prints an advisory and uses `bounds`. A change prints an advisory.

## Examples

### A click-through overlay on the whole monitor

```vue
<script setup lang="ts">
import { SkWindow } from "@skathi-native/runtime";

defineProps<{ countdown: number }>();
</script>

<template>
  <SkWindow cover="monitor" backdrop="transparent" always-on-top ignore-mouse-events :focusable="false">
    <div class="countdown">{{ countdown }}</div>
  </SkWindow>
</template>

<style scoped>
.countdown { position: fixed; right: 48px; bottom: 48px; font-size: 64px; }
</style>
```

## Limitations

- On macOS and Linux, each show sizes the window to the whole display it is on, but the window is not made borderless, and `monitor` is ignored.
- On Linux under Wayland, the window cannot be placed or sized to the display.

## Related

- [<SkWindow monitor>](sk-window-monitor.md)
- [<SkWindow ignoreMouseEvents>](sk-window-ignore-mouse-events.md)
- [<SkWindow focusable>](sk-window-focusable.md)
