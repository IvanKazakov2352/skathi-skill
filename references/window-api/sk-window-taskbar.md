# <SkWindow taskbar>

> Sets whether the pop-out has its own taskbar button or belongs to the main window.

Source: https://skathi.land/window-api/sk-window-taskbar/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow :taskbar="false" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `taskbar` (optional) | `boolean` | `false` ties the pop-out to the main window. Default: ``true``. |

## Behavior

- Creation-time: only the value at mount counts. To change it, close and reopen the window, for example with a `:key`, or `{#key}` in Svelte.
- On Windows, with `false`, the main window owns the pop-out: it has no taskbar button and no Alt+Tab entry, stays above the main window and minimizes with it.
- On macOS, with `false`, the pop-out is a child window of the main window while it is shown: it stays above the main window, moves when the main window is dragged, and hides and minimizes with it. Unlike an owned window on Windows, it also moves with the main window. While the pop-out is hidden it is not attached, so showing the main window again does not show it.
- A change prints an advisory.

## Examples

### A find bar that belongs to the main window

```vue
<script setup lang="ts">
import { SkWindow } from "@skathi-native/runtime";
</script>

<template>
  <SkWindow title="Find" :taskbar="false" :bounds="{ width: 360, height: 56 }" activate>
    <input class="find" placeholder="Find in document" />
  </SkWindow>
</template>
```

## Limitations

- On Linux, it does nothing.

## Related

- [<SkWindow focusable>](sk-window-focusable.md)
- [appWindow.hide()](hide.md)
