# <SkWindow minWidth>

> Sets the narrowest the user can make the pop-out, in CSS px.

Source: https://skathi.land/window-api/sk-window-min-width/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow :min-width="240" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `minWidth` (optional) | `number` | Minimum client width. |

## Behavior

- Applies at creation and live. The missing side is unconstrained.

## Examples

### Keep the palette's swatches readable

```vue
<script setup lang="ts">
import { SkWindow } from "@skathi-native/runtime";
</script>

<template>
  <SkWindow title="Palette" :min-width="240" :min-height="200">
    <slot />
  </SkWindow>
</template>
```

## Related

- [<SkWindow minHeight>](sk-window-min-height.md)
- [window.minWidth](config-window-min-width.md)
