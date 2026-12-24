# <SkWindow>

> Opens a second OS window that paints part of the same component tree.

Source: https://skathi.land/window-api/sk-window/

- Kind: Component (Pop-out windows)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
import { SkWindow } from "@skathi-native/runtime";

<SkWindow v-if="open" title="Palette" :bounds="{ width: 320, height: 400 }" @close="open = false">
  …
</SkWindow>
```

## Behavior

- Mounting it opens the window on the next tick, and unmounting it closes the window. Drive it with `v-if`, or `{#if}` in Svelte.
- The slot stays in the same component tree, with the same reactive state: a click in the pop-out runs the same handler as in the main window. Nothing is copied or messaged.
- The content stops painting in the main window at once. It is wrapped in a `<div class="sk-window-root">` that fills the pop-out and receives the component's attributes.
- CSS inside it, such as `@media`, `position: fixed` and `env(titlebar-area-*)`, answers for the pop-out. `window.innerWidth`, `matchMedia()` and `appWindow` still answer for the main window.
- Focus is per window: an `<input>` in the pop-out keeps its focus while the main window keeps its own.
- All pop-outs close when the main window closes. A pop-out cannot cancel its own close.
- It follows `appWindow.theme`.
- In Svelte, the props keep their camelCase names, the events are the callback props `onopen`, `onclose`, `onerror`, `onfocus`, `onblur`, `onresize`, `onmove`, `onshow` and `onhide`, and the exposed values are read with `bind:el`, `bind:windowId`, `bind:width`, `bind:height` and `bind:scale`. `bind:this` gives `focus()`, `getBounds()` and `mapFromMain()`.

## Examples

### A floating color palette

```vue
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";

const showPalette = ref(false);
const brush = ref("charcoal");
const colors = ["charcoal", "rust", "moss", "slate"];
</script>

<template>
  <button @click="showPalette = !showPalette">Palette</button>
  <canvas class="sheet" :data-brush="brush" />

  <SkWindow v-if="showPalette" title="Palette" :bounds="{ width: 240, height: 320 }" always-on-top @close="showPalette = false">
    <button v-for="c in colors" :key="c" :class="{ on: brush === c }" @click="brush = c">{{ c }}</button>
  </SkWindow>
</template>
```

## Edge cases

- If the app does not unmount the component in `@close`, the content paints in the main window again.
- A `<SkWindow>` inside another is opened as a sibling window, with an advisory.
- The same element cannot be painted by two windows; a second open is refused.
- A `<Teleport :to>` into its `el` works, which moves existing content into the pop-out. Svelte has no `<Teleport>`: put the content in the children, or mount a component into `el` with Svelte's `mount(Comp, { target: el })`.

## Limitations

- On macOS, `monitor` does nothing. On Linux, `taskbar` and `monitor` do nothing, `focusable` only keeps the window from being activated when it is shown, and `mapFromMain()` returns `null`. Each prop lists its other gaps, mostly under Wayland.

## Related

- [<SkWindow @close>](sk-window-event-close.md)
- [<SkWindow bounds>](sk-window-bounds.md)
- [<SkWindow> el](sk-window-el.md)
- [window.open()](window-open.md)
