# <SkWindow resizable>

> Sets whether the user can resize the pop-out.

Source: https://skathi.land/window-api/sk-window-resizable/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow :resizable="false" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `resizable` (optional) | `boolean` | `false` removes the resize edges. Default: ``true``. |

## Behavior

- Creation-time: only the value at mount counts. To change it, close and reopen the window, for example with a `:key`, or `{#key}` in Svelte.
- A change prints an advisory.

## Examples

### A fixed-size color picker

```vue
<script setup lang="ts">
import { SkWindow } from "@skathi-native/runtime";
</script>

<template>
  <SkWindow title="Pick a color" :resizable="false" :bounds="{ width: 280, height: 320 }">
    <input type="color" />
  </SkWindow>
</template>
```

## Related

- [window.resizable](config-window-resizable.md)
- [<SkWindow minWidth>](sk-window-min-width.md)
