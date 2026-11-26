# document.exitFullscreen()

> Takes the current element out of fullscreen.

Source: https://skathi.land/window-api/exit-fullscreen/

- Kind: Method (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Document/exitFullscreen

## Syntax

```ts
document.exitFullscreen(): Promise<void>
```

Returns: A promise that resolves when the element has left fullscreen, or at once if nothing is fullscreen.

## Behavior

- It leaves one level: the element requested before it becomes fullscreen again. When none is left, the window leaves fullscreen, unless `setFullscreen(true)` had made it fullscreen before.
- On Windows, the windowed rectangle is restored exactly.

## Examples

### Leave fullscreen from a Done button

```vue
<script setup lang="ts">
const done = () => document.exitFullscreen();
</script>

<template>
  <div class="slideshow">
    <slot />
    <button class="done" @click="done">Done</button>
  </div>
</template>
```

## Related

- [Element.requestFullscreen()](request-fullscreen.md)
- [document.fullscreenElement](fullscreen-element.md)
