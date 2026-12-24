# SkWindow

> The component that opens a second OS window painting part of your component tree, with the same state and no message passing. What it renders, its props, events and exposed values, and where the full guide is.

Source: https://skathi.land/elements/sk-window/


A floating color palette, an inspector the user drags to a second monitor, a find bar, a tooltip that hangs outside the main window, a countdown drawn over the desktop: each is a second window. In Skathi you get one by wrapping part of your template in `SkWindow`.

There is no second app behind it, no message passing and no serialization. `SkWindow` is a component, not a custom element. It renders an ordinary `div`, and Skathi paints that `div` and everything inside it in a window of its own. The components inside keep running in the same app, on the same reactive state, so a click in the pop-out updates the main window in the same frame. It is also the only way to get a second window: `window.open()` returns `null`.

[Pop-out windows](../guides/pop-out-windows.md) is the full guide: tooltips that follow the main window, click-through overlays, owned windows, focus, screen-capture protection, multiple monitors and the platform table. This page is the summary.

## Open and close a window

Mount it to open the window, unmount it to close the window. Handle `close` by unmounting, so a close from the title bar's button ends the same way as one from your code:

```vue title="NotesPopout.vue"
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow, type SkWindowMetrics } from "@skathi-native/runtime";

const notesOpen = ref(false);
const note = ref("");
const size = ref("");

function onResize(m: SkWindowMetrics) {
  size.value = `${Math.round(m.width)} × ${Math.round(m.height)}`;
}
</script>

<template>
  <main class="page">
    <button @click="notesOpen = !notesOpen">{{ notesOpen ? "Close notes" : "Open notes" }}</button>
    <p>{{ note.length }} characters</p>
    <SkWindow
      v-if="notesOpen"
      title="Notes"
      :bounds="{ width: 360, height: 280 }"
      activate
      @close="notesOpen = false"
      @resize="onResize"
    >
      <textarea v-model="note" class="notes" />
      <footer class="size">{{ size }}</footer>
    </SkWindow>
  </main>
</template>

<style>
.page {
  padding: 24px;
}
.notes {
  width: 100%;
  height: 200px;
  padding: 12px;
}
@media (max-width: 300px) {
  .size {
    display: none;
  }
}
</style>
```

```svelte title="NotesPopout.svelte"
<script lang="ts">
  import { SkWindow, type SkWindowMetrics } from "@skathi-native/runtime/svelte";

  let notesOpen = $state(false);
  let note = $state("");
  let size = $state("");

  function onResize(m: SkWindowMetrics) {
    size = `${Math.round(m.width)} × ${Math.round(m.height)}`;
  }
</script>

<main class="page">
  <button onclick={() => (notesOpen = !notesOpen)}>{notesOpen ? "Close notes" : "Open notes"}</button>
  <p>{note.length} characters</p>
  {#if notesOpen}
    <SkWindow
      title="Notes"
      bounds={{ width: 360, height: 280 }}
      activate
      onclose={() => (notesOpen = false)}
      onresize={onResize}
    >
      <textarea bind:value={note} class="notes"></textarea>
      <footer class="size">{size}</footer>
    </SkWindow>
  {/if}
</main>

<style>
  .page {
    padding: 24px;
  }
  .notes {
    width: 100%;
    height: 200px;
    padding: 12px;
  }
  @media (max-width: 300px) {
    .size {
      display: none;
    }
  }
</style>
```

## A palette beside the main window

A palette edits what the main window shows. Leave `activate` off so it appears without taking the keyboard, and `:taskbar="false"` makes it an owned window on Windows: no taskbar button, and always above the main window.

```vue title="Palette.vue"
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow, type SkWindowBounds } from "@skathi-native/runtime";
import { appWindow } from "skathi:app";
import { os } from "skathi:os";

const colors = ["#e5484d", "#f76b15", "#ffc53d", "#30a46c", "#0090ff", "#8e4ec6"];
const ink = ref("#0090ff");
const open = ref(false);
const bounds = ref<SkWindowBounds>({ width: 200, height: 260 });

function showPalette() {
  if (os.platform !== "linux") {
    const main = appWindow.getBounds();
    bounds.value = { x: main.x + main.width + 8, y: main.y, width: 200, height: 260 };
  }
  open.value = true;
}
</script>

<template>
  <main class="editor">
    <div class="canvas" :style="{ background: ink }" />
    <button v-if="!open" @click="showPalette">Show palette</button>
    <SkWindow v-if="open" title="Palette" :bounds="bounds" :taskbar="false" :min-width="160" @close="open = false">
      <div class="swatches">
        <button
          v-for="c in colors"
          :key="c"
          class="swatch"
          :class="{ on: c === ink }"
          :style="{ background: c }"
          @click="ink = c"
        />
      </div>
    </SkWindow>
  </main>
</template>

<style>
.editor {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 24px;
}
.canvas {
  height: 240px;
  border-radius: 12px;
}
.swatches {
  display: grid;
  grid-template-columns: repeat(3, 48px);
  gap: 10px;
  padding: 16px;
}
.swatch {
  width: 48px;
  height: 48px;
  border-radius: 24px;
}
.swatch.on {
  border: 3px solid #ffffff;
}
</style>
```

```svelte title="Palette.svelte"
<script lang="ts">
  import { SkWindow, type SkWindowBounds } from "@skathi-native/runtime/svelte";
  import { appWindow } from "skathi:app";
  import { os } from "skathi:os";

  const colors = ["#e5484d", "#f76b15", "#ffc53d", "#30a46c", "#0090ff", "#8e4ec6"];
  let ink = $state("#0090ff");
  let open = $state(false);
  let bounds = $state<SkWindowBounds>({ width: 200, height: 260 });

  function showPalette() {
    if (os.platform !== "linux") {
      const main = appWindow.getBounds();
      bounds = { x: main.x + main.width + 8, y: main.y, width: 200, height: 260 };
    }
    open = true;
  }
</script>

<main class="editor">
  <div class="canvas" style:background={ink}></div>
  {#if !open}
    <button onclick={showPalette}>Show palette</button>
  {:else}
    <SkWindow title="Palette" {bounds} taskbar={false} minWidth={160} onclose={() => (open = false)}>
      <div class="swatches">
        {#each colors as c (c)}
          <button class="swatch" class:on={c === ink} style:background={c} title={c} onclick={() => (ink = c)}></button>
        {/each}
      </div>
    </SkWindow>
  {/if}
</main>

<style>
  .editor {
    display: flex;
    flex-direction: column;
    gap: 12px;
    padding: 24px;
  }
  .canvas {
    height: 240px;
    border-radius: 12px;
  }
  .swatches {
    display: grid;
    grid-template-columns: repeat(3, 48px);
    gap: 10px;
    padding: 16px;
  }
  .swatch {
    width: 48px;
    height: 48px;
    border-radius: 24px;
  }
  .swatch.on {
    border: 3px solid #ffffff;
  }
</style>
```

## What it renders

`SkWindow` renders a `div.sk-window-root` that fills the window. Attributes and classes you put on `SkWindow` land on that root. Its children are its content.

Skathi runs one JavaScript realm, one app and one element tree. `SkWindow` marks its root node as popped out: the node stops painting in the main window, and a second window paints it and its subtree. Nothing is remounted. The components inside keep their instances, local state and watchers.

The window opens on the next effect cycle after the mount, not inside it. When it closes from outside your code, the subtree is painted inline in the main window again unless you unmount it, which is why the first example sets `notesOpen = false` in `@close`.

## Props, events and exposed values

The props set the window: `title`, `bounds`, `backdrop`, `alwaysOnTop`, `titleBarHeight`, `activate`, `visible`, `fullResolution`, `ignoreMouseEvents`, `contentProtection` and `monitor` apply live; `chrome`, `cover`, `taskbar`, `focusable`, `resizable`, `minWidth` and `minHeight` are read when the window is created. [Live and creation-time props](../guides/pop-out-windows.md#live-and-creation-time-props) has the table, with defaults and platforms.

| Event    | Svelte callback | When                                                                                    |
| -------- | --------------- | --------------------------------------------------------------------------------------- |
| `open`   | `onopen`        | the OS window exists; carries its id, which devtools' `--window` takes                  |
| `close`  | `onclose`       | the window closes: by the user or the OS, or because the component unmounts             |
| `error`  | `onerror`       | the window could not be opened; carries a message, and neither `open` nor `close` fires |
| `focus`  | `onfocus`       | the window gains focus                                                                  |
| `blur`   | `onblur`        | it loses focus                                                                          |
| `resize` | `onresize`      | its size or scale changes; carries `width`, `height` and `scale`                        |
| `show`   | `onshow`        | it is on screen with its first frame drawn: once after it opens, and after each hide    |
| `hide`   | `onhide`        | it is hidden                                                                            |

The component exposes `el` (the root element, usable as a `<Teleport>` target), `windowId`, `width`, `height`, `scale` and `mapFromMain()`. In Svelte they are `bind:` targets, and `bind:this` gives `mapFromMain()`.

## CSS in a pop-out

CSS is evaluated against the window that paints the element: `@media` queries, `env(titlebar-area-*)` and `position: fixed` describe the pop-out. Global JavaScript APIs (`window.innerWidth`, `matchMedia()`, `appWindow`) describe the main window, even when the code runs from a click in a pop-out. [One app, many windows](../guides/pop-out-windows.md#one-app-many-windows) has the full table.

## See also

- [Pop-out windows](../guides/pop-out-windows.md): the guide.
- [`SkWindow` in the Window API reference](../window-api.md): every prop and event.
- [Custom title bar](../guides/custom-title-bar.md): a frameless pop-out with `chrome`.
