# <SkWindow minHeight>

> Sets the shortest the user can make the pop-out, in CSS px.

Source: https://skathi.land/window-api/sk-window-min-height/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow :min-height="200" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `minHeight` (optional) | `number` | Minimum client height. |

## Behavior

- Applies at creation and live. The missing side is unconstrained.

## Examples

### Leave room for a player's controls

```vue
<script setup lang="ts">
import { SkWindow } from "@skathi-native/runtime";
</script>

<template>
  <SkWindow title="Player" :min-height="160">
    <video src="assets/clip.mp4" controls />
  </SkWindow>
</template>
```

## Related

- [<SkWindow minWidth>](sk-window-min-width.md)
- [window.minHeight](config-window-min-height.md)
