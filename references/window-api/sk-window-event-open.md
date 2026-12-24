# <SkWindow @open>

> Fires when the pop-out's OS window exists.

Source: https://skathi.land/window-api/sk-window-event-open/

- Kind: Event (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow @open="(windowId: number) => void" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `windowId` | `number` | The window's id, the one the devtools control script's `--window` takes. |

## Behavior

- Live prop changes start reaching the window from here.
- In Svelte, it is the `onopen` callback prop.

## Examples

### Log the id to target the window in devtools

```vue
<script setup lang="ts">
import { SkWindow } from "@skathi-native/runtime";
</script>

<template>
  <SkWindow title="Inspector" @open="(id) => console.info('inspector window', id)">
    <slot />
  </SkWindow>
</template>
```

## Related

- [<SkWindow> windowId](sk-window-window-id.md)
- [<SkWindow @close>](sk-window-event-close.md)
- [<SkWindow @error>](sk-window-event-error.md)
