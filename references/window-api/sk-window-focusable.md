# <SkWindow focusable>

> Sets whether the pop-out can ever become the active window.

Source: https://skathi.land/window-api/sk-window-focusable/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow :focusable="false" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `focusable` (optional) | `boolean` | `false` never activates the window. Default: ``true``. |

## Behavior

- Creation-time: only the value at mount counts. To change it, close and reopen the window, for example with a `:key`, or `{#key}` in Svelte.
- With `false`, a click reaches the window without activating it: the main window stays active and gets no `blur`, and keys keep going to the main window. Route arrows and Enter to the pop-out's content yourself, as a menu does.
- On Windows, the window also has no taskbar or Alt+Tab entry.
- On macOS, the window is a nonactivating panel at the normal window level; use `alwaysOnTop` to keep it above other apps' windows. Hover and the cursor work in it while it is not the key window, and it stays visible when the app is not active.
- A change prints an advisory.
- Like Electron's `focusable: false`.

## Examples

### A heads-up display that never takes focus

```vue
<script setup lang="ts">
import { SkWindow } from "@skathi-native/runtime";

defineProps<{ fps: number }>();
</script>

<template>
  <SkWindow title="HUD" :focusable="false" always-on-top :bounds="{ x: 24, y: 24, width: 160, height: 48 }">
    <span class="fps">{{ fps }} fps</span>
  </SkWindow>
</template>
```

## Limitations

- On Linux, it only keeps the pop-out from being activated when it is shown; a click still activates it.

## Related

- [<SkWindow activate>](sk-window-activate.md)
- [<SkWindow taskbar>](sk-window-taskbar.md)
- [<SkWindow ignoreMouseEvents>](sk-window-ignore-mouse-events.md)
