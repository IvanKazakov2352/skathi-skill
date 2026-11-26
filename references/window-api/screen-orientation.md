# screen.orientation

> Reports whether the main window's display is landscape or portrait.

Source: https://skathi.land/window-api/screen-orientation/

- Kind: Property (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Screen/orientation

## Syntax

```ts
readonly screen.orientation: { type: "landscape-primary" | "portrait-primary"; angle: 0; lock(): Promise<never>; unlock(): void }
```

## Behavior

- `type` is `landscape-primary` when the display is at least as wide as it is tall. `angle` is always `0`.
- `lock()` rejects with `NotSupportedError`, as in desktop browsers.

## Examples

### Stack panes on a portrait monitor

```vue
<script setup lang="ts">
const portrait = screen.orientation.type.startsWith("portrait");
</script>

<template>
  <div class="panes" :class="portrait ? 'stacked' : 'side-by-side'"><slot /></div>
</template>
```

## Edge cases

- It never fires `change`; read it again on `resize`.

## Related

- [window.screen](screen.md)
