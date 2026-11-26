# <SkWindow contentProtection>

> Keeps the pop-out out of screenshots and screen sharing.

Source: https://skathi.land/window-api/sk-window-content-protection/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow :content-protection="true" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `contentProtection` (optional) | `boolean` | `true` excludes the window from capture. Default: ``false``. |

## Behavior

- Live: a change on a mounted `<SkWindow>` applies to the open window, shortly after the change.
- On Windows 10 version 2004 and later, the window is left out of captures. On earlier versions it is captured as black.
- On macOS, it sets the window's sharing type to none.
- Like Electron's `setContentProtection(true)`.

## Examples

### Hide a password reveal window from screen sharing

```vue
<script setup lang="ts">
import { SkWindow } from "@skathi-native/runtime";

defineProps<{ secret: string }>();
</script>

<template>
  <SkWindow title="Password" content-protection :bounds="{ width: 320, height: 120 }">
    <code class="secret">{{ secret }}</code>
  </SkWindow>
</template>
```

## Limitations

- On Linux, it does nothing.

## Related

- [<SkWindow>](sk-window.md)
