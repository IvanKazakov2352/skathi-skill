# Pop-out windows

> Open part of your component tree in its own OS window with SkWindow, for palettes, inspectors, tooltips and click-through overlays.

Source: https://skathi.land/guides/pop-out-windows/


`<SkWindow>` opens a second OS window that paints part of your component tree. There is no second app, no message passing and no serialization: the pop-out runs the same components on the same reactive state, so a click in it updates the main window in the same frame. This guide covers the model first, then opening and closing, which props apply live, and the common scenarios: palettes, tooltips that follow the main window, menus past the window's edge, click-through overlays, owned windows, focus, screen-capture protection and multiple monitors. A few props work on Windows only, and Wayland on Linux limits a few more; each section says so. The [platform table](#platform-support) collects them.

## One app, many windows

Skathi runs one JavaScript realm, one Vue or Svelte app and one element tree. `<SkWindow>` marks a node of that tree as popped out. The node stops painting in the main window, and a second window paints it and its subtree. Nothing is remounted: the components inside keep their instances, their local state and their watchers. A handler that runs from a click in the pop-out is the same function, reading the same refs.

That has one consequence to keep in mind. Global JavaScript APIs describe the **main** window, even when the code runs from a click in a pop-out. CSS is evaluated against the window that **paints** the element.

| You use                                                          | Inside a pop-out it describes                           |
| ---------------------------------------------------------------- | ------------------------------------------------------- |
| `window.innerWidth`, `innerHeight`, `devicePixelRatio`, `screen` | The main window and its display                         |
| `matchMedia()`                                                   | The main window                                         |
| `appWindow`, `document.title`, `document.hasFocus()`             | The main window                                         |
| `resize`, `focus` and `blur` on `window` and `appWindow`         | The main window                                         |
| `@media` (width, height, `prefers-color-scheme`, `display-mode`) | The pop-out                                             |
| `env(titlebar-area-*)`                                           | The pop-out                                             |
| `position: fixed`                                                | The pop-out's edges                                     |
| `@keyframes` declared inside an `@media` block                   | Chosen against the pop-out                              |
| The pop-out's own size                                           | `@resize`, or the exposed `width`, `height` and `scale` |

Pop-outs follow [`appWindow.theme`](../window-api/theme.md). They do not follow later changes to `appWindow.backdrop`: each pop-out's material defaults to the `backdrop` in `sk.config.json`, or to its own [`backdrop`](../window-api/sk-window-backdrop.md) prop.

An app's [`finalColor`](final-color.md) shader runs on every window. Pass the id from `@open` as the second argument to [`appWindow.setFinalColorParams()`](../window-api/set-final-color-params.md) to change the shader's parameters for just that pop-out.

`window.open()` is not a way to get a second window. It always returns `null`: an `http:`, `https:` or `mailto:` URL opens in the system browser or mail client, and any other call does nothing. Use `<SkWindow>` instead.

## Open and close a pop-out

Mount `<SkWindow>` to open the window, and unmount it to close it. Drive both with `v-if`, or `{#if}` in Svelte:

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

- The character count in the main window updates as you type in the pop-out, because `note` is one ref, or one `$state` in Svelte.
- `@media (max-width: 300px)` is evaluated against the pop-out, so the size footer hides when the pop-out is narrow, whatever the main window's width.
- The window opens on the next effect cycle, not inside the mount. [`@open`](../window-api/sk-window-event-open.md) fires when it exists, with the window id that devtools' `--window` flag takes.
- `<SkWindow>` renders a `div.sk-window-root` that fills the window. Attributes and classes you put on `<SkWindow>` land on that root, and the exposed `el` ref can be a `<Teleport>` target.

### In Svelte

The props keep their camelCase names (`alwaysOnTop`, `taskbar={false}`). Events use callback props such as `onresize`, `onmove` and `onclose`. `bind:el`, `bind:windowId`, `bind:width`, `bind:height` and `bind:scale` read the exposed values. `bind:this` gives the component methods `focus()`, `getBounds()` and `mapFromMain()`.

Svelte has no `<Teleport>`. Put the pop-out's content in its children, or mount a component into the root with `mount(Panel, { target: el })` once `bind:el` has set `el`, and `unmount` it in `onclose`. That `mount` also unmounts it when the app reloads. A `class` you pass to `<SkWindow>` is not scoped to your component, so style it with `:global()` or wrap the content in an element of your own, as the samples do.

### Save and restore window state

Pass [`maximized`](../window-api/sk-window-maximized.md) when mounting to reopen a saved layout. Save the normal bounds separately, so restoring the window gives it the right size. Set `resizable` to `false` to disable maximizing.

```vue
<SkWindow
  ref="panel"
  chrome="hidden"
  :maximized="startMaximized"
  @maximize="saveMaximized(true)"
  @unmaximize="saveMaximized(false)"
>
  <button @click="panel?.toggleMaximize()">
    {{ panel?.maximized ? "Restore size" : "Maximize" }}
  </button>
  <button @click="panel?.minimize()">Minimize</button>
</SkWindow>
```

The ref exposes reactive `maximized` and [`minimized`](../window-api/sk-window-minimized.md) values. They update before `maximize`, `unmaximize`, `minimize` and `restore` handlers run, including when a native control or an OS shortcut changes the state. In Svelte read both values on `bind:this`. The `maximized` prop only sets the initial state. The callbacks are `onmaximize`, `onunmaximize`, `onminimize` and `onrestore`.

Call [`maximize()`](../window-api/sk-window-maximize.md), [`unmaximize()`](../window-api/sk-window-unmaximize.md), [`toggleMaximize()`](../window-api/sk-window-toggle-maximize.md), [`minimize()`](../window-api/sk-window-minimize.md) or [`restore()`](../window-api/sk-window-restore.md) on either framework’s ref. Calls before `open` or after `close` do nothing.

On Windows an owned pop-out minimizes with its owner. On macOS maximize uses AppKit zoom. Wayland lets a window request minimization but does not report minimized state or allow programmatic restoration.

### The @close contract

[`@close`](../window-api/sk-window-event-close.md) fires whenever the window closes: the user clicked its close button, the app is shutting down, or your code unmounted the component. For a close from outside your code, handle it by unmounting, which is what `notesOpen = false` does. In Svelte the handler is the `onclose` callback prop.

If you do not unmount, the subtree comes back: it is painted inline in the main window again, at its place in the tree, with its state intact. The component stays closed. It does not open a new window until it is mounted again.

<Demo
  id="pop-out/reattach"
  caption="Closing a pop-out that is not driven by v-if puts its subtree back inline in the main window."
/>

```vue title="ReattachCounter.vue"
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";

const count = ref(0);
</script>

<template>
  <main class="page">
    <p>The counter opens in its own window. Close that window and the counter returns here.</p>
    <SkWindow title="Counter" :bounds="{ width: 240, height: 160 }">
      <div class="panel">
        <button @click="count++">Clicked {{ count }} times</button>
      </div>
    </SkWindow>
  </main>
</template>

<style>
.page {
  padding: 24px;
}
.panel {
  padding: 16px;
}
</style>
```

```svelte title="ReattachCounter.svelte"
<script lang="ts">
  import { SkWindow } from "@skathi-native/runtime/svelte";

  let count = $state(0);
</script>

<main class="page">
  <p>The counter opens in its own window. Close that window and the counter returns here.</p>
  <SkWindow title="Counter" bounds={{ width: 240, height: 160 }}>
    <div class="panel">
      <button onclick={() => count++}>Clicked {count} times</button>
    </div>
  </SkWindow>
</main>

<style>
  .page {
    padding: 24px;
  }
  .panel {
    padding: 16px;
  }
</style>
```

When your app closes the window by unmounting it, `@close` fires synchronously as the unmount starts, before the OS window is gone. It fires at most once per window, and not at all for a window that never opened, so cleanup that must run on every close can live in the `@close` handler.

A pop-out cannot refuse to close: it has no `close-requested` event. When the main window closes, the app quits and every pop-out closes with it.

## Live and creation-time props

Some props are read once, when the window is created. Others are applied to the open window when they change. Live changes apply asynchronously, after `@open`.

| Prop                                                                                             | Default           | Applies              | Effective on                             |
| ------------------------------------------------------------------------------------------------ | ----------------- | -------------------- | ---------------------------------------- |
| [`title`](../window-api/sk-window-title.md)                                                          | `"Skathi"`        | Live                 | All                                      |
| [`bounds`](../window-api/sk-window-bounds.md)                                                        | 420 × 320         | Live                 | All; position not on Wayland             |
| [`backdrop`](../window-api/sk-window-backdrop.md)                                                    | Config `backdrop` | Live                 | All, resolved per OS                     |
| [`alwaysOnTop`](../window-api/sk-window-always-on-top.md)                                            | `false`           | Live                 | All but Wayland                          |
| [`titleBarHeight`](../window-api/sk-window-title-bar-height.md)                                      | 32                | Live                 | All                                      |
| [`activate`](../window-api/sk-window-activate.md)                                                    | `false`           | Live, read each show | All                                      |
| [`visible`](../window-api/sk-window-visible.md)                                                      | `true`            | Live                 | All; Wayland minimizes instead of hiding |
| [`fullResolution`](../window-api/sk-window-full-resolution.md)                                       | `false`           | Live                 | All                                      |
| [`ignoreMouseEvents`](../window-api/sk-window-ignore-mouse-events.md)                                | `false`           | Live                 | Windows, macOS, Wayland                  |
| [`contentProtection`](../window-api/sk-window-content-protection.md)                                 | `false`           | Live                 | Windows, macOS                           |
| [`monitor`](../window-api/sk-window-monitor.md)                                                      | Main's monitor    | Live, with `cover`   | Windows                                  |
| [`chrome`](../window-api/sk-window-chrome.md)                                                        | `"default"`       | Creation; advises    | All                                      |
| [`cover`](../window-api/sk-window-cover.md)                                                          | none              | Creation; advises    | Windows; display-sized elsewhere         |
| [`taskbar`](../window-api/sk-window-taskbar.md)                                                      | `true`            | Creation; advises    | Windows, macOS                           |
| [`focusable`](../window-api/sk-window-focusable.md)                                                  | `true`            | Creation; advises    | Windows, macOS                           |
| [`maximized`](../window-api/sk-window-maximized.md)                                                  | `false`           | Creation             | Resizable windows                        |
| [`resizable`](../window-api/sk-window-resizable.md)                                                  | `true`            | Creation; advises    | All                                      |
| [`minWidth`](../window-api/sk-window-min-width.md), [`minHeight`](../window-api/sk-window-min-height.md) | none              | Live                 | All                                      |
| [`maxWidth`](../window-api/sk-window-max-width.md), [`maxHeight`](../window-api/sk-window-max-height.md) | none              | Live                 | All                                      |
| [`aspectRatio`](../window-api/sk-window-aspect-ratio.md)                                             | none              | Live                 | All                                      |
| [`opacity`](../window-api/sk-window-opacity.md)                                                      | `1`               | Live                 | Windows, macOS and composited X11        |
| [`visibleOnAllWorkspaces`](../window-api/sk-window-visible-on-all-workspaces.md)                     | `false`           | Live                 | macOS with a supporting window manager   |
| [`trafficLightPosition`](../window-api/sk-window-traffic-light-position.md)                          | automatic         | Live                 | macOS                                    |

"Advises" means a change on an open window prints an advisory and does nothing. To change a creation-time prop, remount the window, for example with a `:key`, or a `{#key}` block in Svelte, that includes the value. [`SK_WINDOW_CREATION_TIME_PROPS`](../window-api/sk-window-creation-time-props.md) lists exactly the creation-time props.

`minWidth` and `minHeight` each work on their own, in a pop-out as in the main window's config.

## Palettes and inspectors

A palette is a small window that edits the document in the main window. It should not take the keyboard when it appears, and it should stay with the main window rather than float over every other app.

<Demo
  id="pop-out/palette"
  caption="A floating color palette: clicking a swatch in it recolors the canvas in the main window, because both windows share the same reactive state."
/>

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

- `activate` is left at `false`, so the palette appears without taking focus, and the caret stays where it was in the main window.
- `:taskbar="false"` makes the palette an owned window on Windows (no taskbar button, no Alt+Tab entry, always above the main window, and minimized with it) and a child window of the main window on macOS. See [Owned windows](#owned-windows).
- The palette opens to the right of the main window. `appWindow.getBounds()` gives the main window's outer rect in CSS px of screen space, the same space as `bounds` when all monitors share one scale. Under Wayland the compositor places windows and the main window's position is unknown, so the sample passes only a size on Linux.
- Use [`alwaysOnTop`](../window-api/sk-window-always-on-top.md) instead when the palette must stay above other apps' windows too. It does nothing under Wayland.

An inspector is the same pattern with a bigger window and `resizable` left on. Either one can use `chrome="hidden"` and draw a compact caption with `app-region: drag` and `--window-control: close`, as in [Custom title bars](custom-title-bar.md). A pop-out never gets the host's caption buttons or fallback strip. With `chrome="hidden"`, its `env(titlebar-area-*)` always reports x and y 0, the window's width, and the `titleBarHeight` prop.

## Tooltips that follow the main window

A pop-out can show something outside the main window's edges, such as a tooltip, a drag preview or a callout, positioned against an element of the main window. [`mapFromMain(el)`](../window-api/sk-window-map-from-main.md), exposed on the `<SkWindow>` ref (`bind:this` in Svelte), returns where a main-window element is, in the pop-out's CSS px and relative to its root. It maps through screen coordinates, so it holds across monitors with different scales.

The usual host for such content is a transparent, click-through window that covers the monitor. You then place the content absolutely at the mapped rect.

<Demo
  id="pop-out/follow"
  caption="A pop-out tooltip tracks the selected row of the main window with mapFromMain while the list scrolls."
/>

```vue title="FollowTooltip.vue"
<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from "vue";
import { SkWindow, type SkWindowTarget } from "@skathi-native/runtime";
import { appWindow } from "skathi:app";
import { os } from "skathi:os";

type Rect = { x: number; y: number; width: number; height: number };
type Overlay = { mapFromMain(target: SkWindowTarget | null): Rect | null };

const isWindows = os.platform === "win32";
const tracks = Array.from({ length: 40 }, (_, i) => `Track ${i + 1}`);
const selected = ref<number | null>(null);
const list = ref<SkWindowTarget | null>(null);
const overlay = ref<Overlay | null>(null);
const tip = ref<Rect | null>(null);
const rows = new Map<number, SkWindowTarget>();
const label = computed(() => (selected.value === null ? "" : `${tracks[selected.value]}, 3:41`));

const rowRef = (i: number) => (el: unknown) => {
  if (el) rows.set(i, el as SkWindowTarget);
  else rows.delete(i);
};

function place() {
  const row = selected.value === null ? undefined : rows.get(selected.value);
  const r = row && overlay.value ? overlay.value.mapFromMain(row) : null;
  const box = overlay.value ? overlay.value.mapFromMain(list.value) : null;
  if (r && box && r.y + r.height > box.y && r.y < box.y + box.height) tip.value = r;
  else tip.value = null;
}

let frame = 0;
function schedule() {
  cancelAnimationFrame(frame);
  frame = requestAnimationFrame(place);
}

function select(i: number) {
  selected.value = selected.value === i ? null : i;
  schedule();
}

onMounted(() => {
  appWindow.addEventListener("move", schedule);
  window.addEventListener("resize", schedule);
});
onBeforeUnmount(() => {
  appWindow.removeEventListener("move", schedule);
  window.removeEventListener("resize", schedule);
  cancelAnimationFrame(frame);
});
</script>

<template>
  <div ref="list" class="list" @scroll="schedule">
    <div
      v-for="(t, i) in tracks"
      :key="t"
      :ref="rowRef(i)"
      class="row"
      :class="{ on: selected === i }"
      @click="select(i)"
    >
      {{ t }}
    </div>
  </div>
  <SkWindow
    v-if="isWindows"
    ref="overlay"
    class="layer"
    title="Track details"
    cover="monitor"
    chrome="hidden"
    backdrop="transparent"
    always-on-top
    ignore-mouse-events
    :focusable="false"
    :visible="tip !== null"
  >
    <div v-if="tip" class="tip" :style="{ left: `${tip.x + tip.width + 12}px`, top: `${tip.y}px` }">{{ label }}</div>
  </SkWindow>
</template>

<style>
.list {
  height: 100%;
  overflow-y: auto;
  padding: 8px;
}
.row {
  padding: 8px 12px;
  border-radius: 6px;
}
.row.on {
  background: #0090ff40;
}
.layer {
  position: relative;
}
.tip {
  position: absolute;
  padding: 8px 12px;
  border-radius: 8px;
  background: #1b1b1bf0;
  color: #ffffff;
  font-size: 12px;
}
</style>
```

```svelte title="FollowTooltip.svelte"
<script lang="ts">
  import { SkWindow, type SkWindowExports, type SkWindowRect } from "@skathi-native/runtime/svelte";
  import { appWindow } from "skathi:app";
  import { os } from "skathi:os";

  const isWindows = os.platform === "win32";
  const tracks = Array.from({ length: 40 }, (_, i) => `Track ${i + 1}`);
  let selected = $state<number | null>(null);
  let list = $state<HTMLElement>();
  let overlay = $state<SkWindowExports>();
  let tip = $state<SkWindowRect | null>(null);
  const rows: HTMLElement[] = [];
  const label = $derived(selected === null ? "" : `${tracks[selected]}, 3:41`);

  function place() {
    const row = selected === null ? undefined : rows[selected];
    const r = row && overlay ? overlay.mapFromMain(row) : null;
    const box = overlay ? overlay.mapFromMain(list) : null;
    if (r && box && r.y + r.height > box.y && r.y < box.y + box.height) tip = r;
    else tip = null;
  }

  let frame = 0;
  function schedule() {
    cancelAnimationFrame(frame);
    frame = requestAnimationFrame(place);
  }

  function select(i: number) {
    selected = selected === i ? null : i;
    schedule();
  }

  $effect(() => {
    appWindow.addEventListener("move", schedule);
    return () => {
      appWindow.removeEventListener("move", schedule);
      cancelAnimationFrame(frame);
    };
  });
</script>

<svelte:window onresize={schedule} />

<div bind:this={list} class="list" onscroll={schedule}>
  {#each tracks as t, i (t)}
    <button bind:this={rows[i]} class="row" class:on={selected === i} onclick={() => select(i)}>{t}</button>
  {/each}
</div>
{#if isWindows}
  <SkWindow
    bind:this={overlay}
    title="Track details"
    cover="monitor"
    chrome="hidden"
    backdrop="transparent"
    alwaysOnTop
    ignoreMouseEvents
    focusable={false}
    visible={tip !== null}
  >
    <div class="layer">
      {#if tip}
        <div class="tip" style:left="{tip.x + tip.width + 12}px" style:top="{tip.y}px">{label}</div>
      {/if}
    </div>
  </SkWindow>
{/if}

<style>
  .list {
    height: 100%;
    overflow-y: auto;
    padding: 8px;
  }
  .row {
    display: block;
    width: 100%;
    padding: 8px 12px;
    border-radius: 6px;
    text-align: left;
  }
  .row.on {
    background: #0090ff40;
  }
  .layer {
    position: relative;
  }
  .tip {
    position: absolute;
    padding: 8px 12px;
    border-radius: 8px;
    background: #1b1b1bf0;
    color: #ffffff;
    font-size: 12px;
  }
</style>
```

- The overlay is created once and kept warm. `:visible` shows it while there is a tip and hides it otherwise, so a new tip costs one frame, not a window creation. `mapFromMain()` works while the window is hidden: for a `cover` window it measures where the next show will put it.
- `place()` runs in `requestAnimationFrame` after a scroll, a row click, a main-window `move` or a `resize`, so it reads the layout of the frame that moved. Do not call `mapFromMain()` on every frame when nothing has changed.
- The tip hides when the selected row scrolls out of the list, by comparing the row with the list's own mapped rect.
- `mapFromMain()` returns `null` before `@open`, after the window closes, and when either element is not painted.

> **Note:** `mapFromMain()` works on Windows and macOS; on Linux it always returns `null`. The sample still mounts the overlay only on Windows, because on macOS and Linux a `cover` window is not made borderless. On macOS, a small pop-out can be placed at the element. On Linux, show the tooltip inside the main window.

## Menus past the window's edge

Use `SkContextMenu` for a menu that can extend past its owner's edges. Pass the `contextmenu` event to `open(event, context)` to open at the pointer. The Menu key and Shift+F10 anchor it to the focused element. For a dropdown button, use `open(element, context)` to open under the button. One menu can serve every row in a list. Its slot receives the value from the latest call as `context`.

```vue title="ContextMenu.vue"
<script setup lang="ts">
import { ref, useTemplateRef } from "vue";
import {
  SkContextMenu,
  SkMenuItem,
  SkMenuSeparator,
  SkSubmenu,
  type SkContextMenuHandle,
} from "@skathi-native/runtime";

const menu = useTemplateRef<SkContextMenuHandle<string>>("menu");
const files = ["Notes.txt", "Draft.txt"];
const last = ref("");
</script>

<template>
  <main class="files">
    <button
      v-for="file in files"
      :key="file"
      @contextmenu.prevent="menu?.open($event, file)"
      @click="menu?.open($event.currentTarget as Element, file)"
    >
      {{ file }}
    </button>
    <output>{{ last }}</output>
  </main>
  <SkContextMenu ref="menu" v-slot="{ context: file }" aria-label="File actions" backdrop="acrylic">
    <SkMenuItem @select="last = 'Opened ' + file">Open</SkMenuItem>
    <SkMenuItem disabled>Rename</SkMenuItem>
    <SkMenuSeparator />
    <SkSubmenu label="Copy">
      <SkMenuItem @select="last = 'Copied ' + file">File name</SkMenuItem>
    </SkSubmenu>
  </SkContextMenu>
</template>

<style>
.files {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 8px;
  padding: 16px;
}
</style>
```

```svelte title="ContextMenu.svelte"
<script lang="ts">
  import {
    SkContextMenu,
    SkMenuItem,
    SkMenuSeparator,
    SkSubmenu,
    type SkContextMenuHandle,
  } from "@skathi-native/runtime/svelte";
  let menu: SkContextMenuHandle<string> | undefined = $state();
  const files = ["Notes.txt", "Draft.txt"];
  let last = $state("");
</script>

<main class="files">
  {#each files as file (file)}
    <button oncontextmenu={(e) => menu?.open(e, file)} onclick={(e) => menu?.open(e.currentTarget, file)}>{file}</button
    >
  {/each}
  <output>{last}</output>
</main>
<SkContextMenu bind:this={menu} aria-label="File actions" backdrop="acrylic">
  {#snippet children({ context: file })}
    <SkMenuItem onselect={() => (last = "Opened " + file)}>Open</SkMenuItem>
    <SkMenuItem disabled>Rename</SkMenuItem>
    <SkMenuSeparator />
    <SkSubmenu label="Copy">
      <SkMenuItem onselect={() => (last = "Copied " + file)}>File name</SkMenuItem>
    </SkSubmenu>
  {/snippet}
</SkContextMenu>

<style>
  .files {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
    padding: 16px;
  }
</style>
```

To open at a saved point, call `open({ x, y }, context)` with client coordinates in CSS pixels. They belong to the main window by default. Pass `{ x, y, owner: element }` to use the coordinates of the window containing that element. For an element anchor, `placement="above"` opens the menu above the element when there is room. The default is `"below"`.

Use `SkMenuItem` for an action, `SkMenuSeparator` to group commands and `SkSubmenu` for another level. Items accept ordinary component content. Selecting an enabled item runs its `select` handler and closes the menu. Up and Down move between enabled items, Right opens a submenu, and Left or Escape returns to its parent. Escape at the top level, an outside press, or `close()` dismisses the menu.

By default (`aim="wedge"`), the trigger stays highlighted as you move diagonally across neighboring rows into its open submenu, even if you pause or make a small correction along the way. Turn away to highlight another row, or click it to act immediately.

The `aim` prop on the root `SkContextMenu` chooses that behavior, and submenus inherit it:

- `"wedge"` (the default) holds the submenu while the pointer stays inside the region between its approach along the trigger and the submenu's near edge, however long it rests there.
- `"motion"` holds it only while the pointer moves toward the submenu's near edge. A step onto another row, or a pause of about 75 ms on one, gives that row the highlight and its submenu. A fast vertical pass over the rows opens nothing until the pointer stops or lingers on one row.
- `"none"` always gives the row under the pointer the highlight.

The arrow keys also visit enabled `menuitemcheckbox` and `menuitemradio` rows. Mark a custom control's row with `data-sk-menu-row` to include it. Left and Right step an enabled range input on that row. For custom handling, listen on the row for the cancelable `menukeydown` keyboard event and call `preventDefault()` for the keys you handle. It carries Left, Right, Space and Enter. The owner window keeps keyboard focus and receives keys the menu leaves unhandled, including Space and Enter before a row is active.

To inspect that movement, enable `debugAim` on the root `SkContextMenu` (Vue `<SkContextMenu debug-aim>`, Svelte `<SkContextMenu debugAim>`). The parent menu draws the hit-tested region in blue (with `aim="motion"`, only the trace) and traces the pointer. Green means a neighboring row yielded to the submenu. A red × marks the most recent sample that released it and stays visible even if another submenu opens. Closing the parent clears the trace. This overlay is off by default.

For a submenu trigger or a panel of your own markup, [build the menu from levels](../elements/sk-context-menu.md#build-a-menu-from-levels).

Each level uses an owned popup that keeps the opening window active. The native host positions it in the monitor's work area. A submenu opens against the parent menu's outer edge, its first row level with the trigger, and flips to the other side at the edge of the work area. Wayland delegates placement to the compositor. If the host cannot open or place a native popup, Skathi draws subsequent menus inside the opening window for the rest of the session. The default `backdrop="acrylic"` uses the Windows system material, behind-window blur on macOS, and an opaque background on Linux. Use the `.sk-context-menu`, `.sk-menu-item` and `.sk-menu-separator` classes to style the menu.

An open menu updates its `backdrop`, `corner` and `shadow` props live. Submenus inherit each setting unless they supply their own value. The default `corner="round"` preserves the usual menu shape. Windows accepts the DWM preferences `"system"`, `"none"`, `"small"` and `"round"` and controls its own shadow. On macOS, `shadow={false}` removes the panel shadow. The small and round corner settings clip its content to 4 and 8 points respectively. AppKit controls the outer window contour. Linux leaves native window decorations to the compositor.

## Click-through overlays

An overlay draws over the desktop, on top of other apps, without getting in the way of the mouse. Four props make one:

- [`cover="monitor"`](../window-api/sk-window-cover.md): a frameless window that covers a whole monitor, taskbar included. `bounds` is ignored. The main window's monitor is used unless [`monitor`](../window-api/sk-window-monitor.md) names another.
- [`ignoreMouseEvents`](../window-api/sk-window-ignore-mouse-events.md): clicks pass through the window to whatever is under it, other apps included. It is live, so you can switch it off while the user interacts with the overlay.
- [`:focusable="false"`](../window-api/sk-window-focusable.md): the window is never activated, never takes the keyboard, and has no taskbar or Alt+Tab entry.
- `backdrop="transparent"` with `chrome="hidden"`: no material and no caption, only what you paint.

<Demo
  id="pop-out/overlay"
  caption="A click-through countdown ring over the desktop while the app and other windows keep working."
/>

```vue title="BreakOverlay.vue"
<script setup lang="ts">
import { computed, onBeforeUnmount, ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";
import { os } from "skathi:os";

const isWindows = os.platform === "win32";
const total = 10;
const left = ref(0);
let timer = 0;

function start() {
  left.value = total;
  clearInterval(timer);
  timer = setInterval(() => {
    left.value -= 1;
    if (left.value <= 0) clearInterval(timer);
  }, 1000);
}
onBeforeUnmount(() => clearInterval(timer));

const ring = computed(() => `conic-gradient(#0090ff ${(left.value / total) * 360}deg, #ffffff26 0deg)`);
</script>

<template>
  <main class="page">
    <button v-if="left === 0" @click="start">Start a 10-second break</button>
    <p v-else>Break ends in {{ left }} s</p>
    <SkWindow
      v-if="isWindows"
      class="overlay"
      title="Break timer"
      cover="monitor"
      chrome="hidden"
      backdrop="transparent"
      always-on-top
      ignore-mouse-events
      :focusable="false"
      :visible="left > 0"
    >
      <div class="ring" :style="{ background: ring }">
        <div class="hole">{{ left }}</div>
      </div>
    </SkWindow>
  </main>
</template>

<style>
.page {
  padding: 24px;
}
.overlay {
  display: flex;
  align-items: flex-end;
  justify-content: flex-end;
  padding: 48px;
}
.ring {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 120px;
  height: 120px;
  border-radius: 60px;
}
.hole {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 96px;
  height: 96px;
  border-radius: 48px;
  background: #1b1b1bf0;
  color: #ffffff;
  font-size: 32px;
}
</style>
```

```svelte title="BreakOverlay.svelte"
<script lang="ts">
  import { SkWindow } from "@skathi-native/runtime/svelte";
  import { os } from "skathi:os";

  const isWindows = os.platform === "win32";
  const total = 10;
  let left = $state(0);
  let timer = 0;

  function start() {
    left = total;
    clearInterval(timer);
    timer = setInterval(() => {
      left -= 1;
      if (left <= 0) clearInterval(timer);
    }, 1000);
  }
  $effect(() => () => clearInterval(timer));

  const ring = $derived(`conic-gradient(#0090ff ${(left / total) * 360}deg, #ffffff26 0deg)`);
</script>

<main class="page">
  {#if left === 0}
    <button onclick={start}>Start a 10-second break</button>
  {:else}
    <p>Break ends in {left} s</p>
  {/if}
  {#if isWindows}
    <SkWindow
      title="Break timer"
      cover="monitor"
      chrome="hidden"
      backdrop="transparent"
      alwaysOnTop
      ignoreMouseEvents
      focusable={false}
      visible={left > 0}
    >
      <div class="overlay">
        <div class="ring" style:background={ring}>
          <div class="hole">{left}</div>
        </div>
      </div>
    </SkWindow>
  {/if}
</main>

<style>
  .page {
    padding: 24px;
  }
  .overlay {
    display: flex;
    align-items: flex-end;
    justify-content: flex-end;
    height: 100%;
    padding: 48px;
  }
  .ring {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 120px;
    height: 120px;
    border-radius: 60px;
  }
  .hole {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 96px;
    height: 96px;
    border-radius: 48px;
    background: #1b1b1bf0;
    color: #ffffff;
    font-size: 32px;
  }
</style>
```

- The overlay is mounted once and toggled with `visible`. A hidden window stays created and keeps painting, so showing it again is one frame. A hidden `cover` window gives back its monitor-sized surface after 30 seconds.
- [`@show`](../window-api/sk-window-event-show.md) fires on each of those shows, with `firstFrameMs`, the time from the show request to the first frame. [`@hide`](../window-api/sk-window-event-hide.md) fires when `visible` goes back to `false`. A pop-out that opens visible gets one `@show` too, timed from the open.
- `alwaysOnTop` keeps the ring above other apps' windows when they are activated.

> **Note:** The sample mounts the overlay on Windows only. On macOS and Linux a `cover` window fills the display but is not made borderless. On Linux, `:focusable="false"` does not keep a click from activating the window. `ignoreMouseEvents` does nothing under X11, and under Wayland `alwaysOnTop` does nothing and `visible` minimizes instead of hiding.

## Owned windows

[`:taskbar="false"`](../window-api/sk-window-taskbar.md) makes the pop-out belong to the main window. On Windows it is an owned window, which:

- has no taskbar button and no Alt+Tab entry;
- always stays above the main window, without being topmost over other apps;
- minimizes and restores with the main window.

On macOS it is a child window of the main window while it is shown. It stays above the main window, hides and minimizes with it, and one shown while the main window is in fullscreen appears in that fullscreen space. Unlike an owned window on Windows, it also moves when the main window is dragged, keeping its place relative to it. A hidden pop-out is not attached, so the main window coming back does not show it.

That suits palettes, inspectors, find bars and menus. It is the only owner relationship Skathi has. Pop-outs are otherwise siblings: a `<SkWindow>` nested inside another is flattened to a sibling window, with an advisory. `taskbar` is creation-time, and on Linux it does nothing.

## Focus

Call [`focus()`](../window-api/sk-window-focus.md) on the component ref to raise a visible, focusable pop-out without hiding and showing it. `focus({ keyboard: false })` only brings it to the front of its level: the app is not activated, and the keyboard stays with whatever window has it. Use it to bring a settings or tool window back over another window while the user keeps typing elsewhere.

Focus is per window. An `<input>` in a pop-out holds the focus in that window while the main window keeps its own focused element.

- [`activate`](../window-api/sk-window-activate.md) (default `false`) decides whether the window takes the keyboard when it is shown. Leave it off for palettes and turn it on for windows the user types into first.
- [`@focus`](../window-api/sk-window-event-focus.md) and [`@blur`](../window-api/sk-window-event-blur.md) report the pop-out's own activation. They arrive with the pop-out's next frame.
- When a pop-out takes focus, the main window loses it: `window` receives [`blur`](../window-api/event-blur.md), and [`appWindow.isFocused()`](../window-api/is-focused.md) turns `false`. A [`:focusable="false"`](../window-api/sk-window-focusable.md) pop-out never takes it, on Windows and macOS, even when it is clicked.
- On Windows, hiding a pop-out with `visible` hands activation back to the main window.

```vue title="FindWindow.vue"
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";
import { appWindow } from "skathi:app";

const findOpen = ref(false);
const findFocused = ref(false);
const query = ref("");
</script>

<template>
  <main class="page">
    <button @click="findOpen = true">Find</button>
    <p>Main window active: {{ appWindow.isFocused() }}. Find window active: {{ findFocused }}.</p>
    <SkWindow
      v-if="findOpen"
      title="Find"
      :bounds="{ width: 320, height: 120 }"
      :taskbar="false"
      activate
      @focus="findFocused = true"
      @blur="findFocused = false"
      @close="findOpen = false"
    >
      <input v-model="query" class="query" placeholder="Search the document" />
    </SkWindow>
  </main>
</template>

<style>
.page {
  padding: 24px;
}
.query {
  width: 100%;
  padding: 8px;
}
</style>
```

```svelte title="FindWindow.svelte"
<script lang="ts">
  import { SkWindow } from "@skathi-native/runtime/svelte";
  import { appWindow } from "skathi:app";

  let findOpen = $state(false);
  let findFocused = $state(false);
  let query = $state("");
</script>

<main class="page">
  <button onclick={() => (findOpen = true)}>Find</button>
  <p>Main window active: {appWindow.isFocused()}. Find window active: {findFocused}.</p>
  {#if findOpen}
    <SkWindow
      title="Find"
      bounds={{ width: 320, height: 120 }}
      taskbar={false}
      activate
      onfocus={() => (findFocused = true)}
      onblur={() => (findFocused = false)}
      onclose={() => (findOpen = false)}
    >
      <input bind:value={query} class="query" placeholder="Search the document" />
    </SkWindow>
  {/if}
</main>

<style>
  .page {
    padding: 24px;
  }
  .query {
    width: 100%;
    padding: 8px;
  }
</style>
```

`activate` is ignored, with an advisory, on a window with `:focusable="false"`. It is read at each show, so you can change it between shows.

## Keep a window out of screen captures

[`contentProtection`](../window-api/sk-window-content-protection.md) excludes a pop-out from screenshots, screen recording and screen sharing. On Windows 10 version 2004 and later the window is left out of the capture entirely. On older versions it is captured as black. It is live, so you can protect the window only while it shows something sensitive.

```vue title="RecoveryCodes.vue"
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";

const open = ref(false);
const revealed = ref(false);
</script>

<template>
  <main class="page">
    <button @click="open = true">Show recovery codes</button>
    <SkWindow
      v-if="open"
      title="Recovery codes"
      :bounds="{ width: 320, height: 220 }"
      :content-protection="revealed"
      @close="open = false"
    >
      <div class="codes">
        <p v-if="revealed">4F7K-29QX · 8LMD-0RTE · ZC3V-71HN</p>
        <button @click="revealed = !revealed">{{ revealed ? "Hide" : "Reveal" }}</button>
      </div>
    </SkWindow>
  </main>
</template>

<style>
.page,
.codes {
  padding: 24px;
}
</style>
```

```svelte title="RecoveryCodes.svelte"
<script lang="ts">
  import { SkWindow } from "@skathi-native/runtime/svelte";

  let open = $state(false);
  let revealed = $state(false);
</script>

<main class="page">
  <button onclick={() => (open = true)}>Show recovery codes</button>
  {#if open}
    <SkWindow
      title="Recovery codes"
      bounds={{ width: 320, height: 220 }}
      contentProtection={revealed}
      onclose={() => (open = false)}
    >
      <div class="codes">
        {#if revealed}
          <p>4F7K-29QX · 8LMD-0RTE · ZC3V-71HN</p>
        {/if}
        <button onclick={() => (revealed = !revealed)}>{revealed ? "Hide" : "Reveal"}</button>
      </div>
    </SkWindow>
  {/if}
</main>

<style>
  .page,
  .codes {
    padding: 24px;
  }
</style>
```

> **Note:** On macOS, `contentProtection` sets the window's sharing type to none. On Linux it does nothing, and the window is captured as usual. It protects only that pop-out: the main window has no equivalent.

## Multiple monitors

All `<SkWindow>` numbers are CSS px. A few rules decide where a pop-out lands:

- **With `x` and `y` in `bounds`**, the window opens there. `bounds` is the client area, and both `x` and `y` must be given. They are CSS px at the main window's scale; on Windows the pop-out opens on the monitor they fall on, also one other than the primary.
- **Without them**, the pop-out opens centered on the main window's monitor, whether it opens visible or hidden. To open next to the main window, compute `x` and `y` from `appWindow.getBounds()`, as the palette sample does.
- **Live `bounds` changes** use the main window's scale for position and size. On Windows this lets you save the client rectangle and reopen it on a display with a different scale. The pop-out's own viewport dimensions use its display's scale.
- **`cover="monitor"`** covers the main window's monitor. `monitor` picks another by its index in the Windows display enumeration. That index is not the same as an index into `screen` or any other API. An index with no monitor behind it falls back to the main window's monitor with an advisory, and changing `monitor` moves a shown cover window live.
- **`mapFromMain()`** maps through screen coordinates, so a tooltip overlay on one monitor can track an element of a main window on another.

[`window.getScreenDetails()`](../window-api/get-screen-details.md) lists the displays in the coordinates of `appWindow.getBounds()`, and [`screen`](../window-api/screen.md) describes the main window's display.

## Platform support

On Windows 11, [`corner`](../window-api/sk-window-corner.md) selects the DWM frame preference (`system`, `none`, `small`, or `round`) or cuts the window to a radius in CSS px. Monitor-cover windows stay square. On macOS, [`shadow`](../window-api/sk-window-shadow.md) controls the AppKit window shadow. Both properties apply live where supported.

| Feature                                               | Windows   | macOS                              | Linux                                          |
| ----------------------------------------------------- | --------- | ---------------------------------- | ---------------------------------------------- |
| Open and close, `title`, shared state, per-window CSS | Supported | Supported                          | Supported                                      |
| `@open`, `@close`, `@focus`, `@blur`, `@resize`       | Supported | Supported                          | Supported                                      |
| `bounds`                                              | Live      | Live                               | Live; Wayland ignores the position             |
| `chrome="hidden"`                                     | Supported | Supported; the traffic lights stay | Supported                                      |
| `resizable`, `activate`, `backdrop`, `titleBarHeight` | Supported | Supported                          | Supported                                      |
| `visible`, `@show`, `@hide`                           | Supported | Supported                          | Supported; Wayland minimizes instead of hiding |
| `alwaysOnTop`                                         | Supported | Supported                          | Supported, except under Wayland                |
| `ignoreMouseEvents`                                   | Supported | Supported                          | Wayland only                                   |
| `contentProtection`                                   | Supported | Supported                          | No-op                                          |
| `cover`                                               | Supported | Fills the display, not borderless  | Fills the display, except under Wayland        |
| `:focusable="false"`                                  | Supported | Supported; a nonactivating panel   | Not activated on show only                     |
| `taskbar`                                             | Supported | Supported; a child window          | No-op                                          |
| `monitor`                                             | Supported | No-op                              | No-op                                          |
| `mapFromMain()`                                       | Supported | Supported                          | Returns `null`                                 |

For code that must run everywhere, open and close with `v-if` or `{#if}` and keep the Windows-only props behind a platform check, as the samples above do with [`os.platform`](../std/os.md) from `skathi:os`.

## Pitfalls

- **Forgetting `@close`, `onclose` in Svelte.** Without it, a closed pop-out's content reappears inline in the main window.
- **Waiting for a window that never opens.** When the system refuses the window, [`@error`](../window-api/sk-window-event-error.md) (`onerror` in Svelte) fires with a message instead of `@open`. The content paints in the main window again; clear the `v-if` flag there to go back to your inline layout.
- **Changing a creation-time prop.** `chrome`, `resizable`, `cover`, `taskbar`, `focusable` and `lowLatencySurface` print an advisory and keep their first value. Remount with a new `:key` (`{#key}` in Svelte).
- **Calling `matchMedia()` for the pop-out.** It answers for the main window. Use CSS `@media`, or the pop-out's `@resize` and exposed `width`.
- **Popping out the same node twice.** A second `<SkWindow>` on a node that is already popped out is refused.
- **Saving a window's position.** Read [`getBounds()`](../window-api/sk-window-get-bounds.md) or listen to [`@move`](../window-api/sk-window-event-move.md) (`onmove` in Svelte). Both return the client rectangle in the CSS px that `bounds` accepts. Wayland keeps screen positions private, so the getter returns `null` there and no move event fires.
- **Unit tests.** In the unit-test harness the host functions are missing and mounting `<SkWindow>` throws. Stub the component in tests.

## See also

- [Windows](windows.md): the main window, `appWindow`, theme and backdrop.
- [Custom title bars](custom-title-bar.md): drag regions and caption buttons for `chrome="hidden"`.
- [Closing and running in the background](closing-and-background.md): what happens to pop-outs when the app closes.
- Reference: [`<SkWindow>`](../window-api/sk-window.md), [`bounds`](../window-api/sk-window-bounds.md), [`chrome`](../window-api/sk-window-chrome.md), [`visible`](../window-api/sk-window-visible.md), [`cover`](../window-api/sk-window-cover.md), [`ignoreMouseEvents`](../window-api/sk-window-ignore-mouse-events.md), [`focusable`](../window-api/sk-window-focusable.md), [`taskbar`](../window-api/sk-window-taskbar.md), [`contentProtection`](../window-api/sk-window-content-protection.md), [`monitor`](../window-api/sk-window-monitor.md), [`mapFromMain()`](../window-api/sk-window-map-from-main.md), [`@close`](../window-api/sk-window-event-close.md), [`@resize`](../window-api/sk-window-event-resize.md), [`@show`](../window-api/sk-window-event-show.md), [`window.open()`](../window-api/window-open.md).
- Web platform: [`window.open`](../web-platform/window-open.md), [`matchMedia`](../web-platform/match-media.md).
