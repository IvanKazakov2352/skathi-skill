# Custom title bars

> Draw your own title bar with drag regions, caption buttons and edge resizing, and know what each OS does with it.

Source: https://skathi.land/guides/custom-title-bar/


By default a Skathi window has no OS caption: your app draws the title bar, the way an installed web app does with Window Controls Overlay. This guide builds that title bar from the ground up. It covers the drag region and the buttons and fields inside it, sizing the bar with `env(titlebar-area-*)`, the host's caption buttons versus your own, double-click to maximize, and resizing the frameless window by its edges. It works on Windows, macOS and Linux. On macOS the traffic lights stay at the left of the bar, and the last sections give the other differences.

## Choose who draws the title bar

The `window` block of `sk.config.json` decides, once, before the window opens. [`titleBarStyle`](../window-api/config-window-title-bar-style.md) has two working values:

| Value                | Who draws the caption | `display-mode`            | Drag regions and `--window-control` |
| -------------------- | --------------------- | ------------------------- | ----------------------------------- |
| `"hidden"` (default) | Your app              | `window-controls-overlay` | Live                                |
| `"default"`          | The OS                | `standalone`              | Inert, with an advisory             |

```json title="sk.config.json" focus=8-9
{
  "window": {
    "title": "Notebook",
    "width": 960,
    "height": 640,
    "minWidth": 480,
    "minHeight": 320,
    "titleBarStyle": "hidden",
    "titleBarHeight": 36
  }
}
```

[`titleBarHeight`](../window-api/config-window-title-bar-height.md) (default 32) is the height of the title bar area. It sets `env(titlebar-area-height)`, the height of the host's caption buttons and, on macOS, where the traffic lights sit.

A few values that look useful do nothing:

- `"titleBarStyle": "hiddenInset"` is treated as `"hidden"` on every OS, macOS included, with an advisory.
- [`"frame": false`](../window-api/config-window-frame.md) prints an advisory and changes nothing. A truly frameless window would lose its shadow, its animations and its resize edges, so Skathi does not offer one. `"hidden"` is the frameless style: the window keeps its OS frame and you draw everything inside it.
- `defineWindow({ titleBarStyle })` and `defineWindow({ frame })` only advise. The style is fixed when the window is created, so change it in `sk.config.json` and restart.

## Make the window draggable

Mark the title bar with [`app-region: drag`](../css/app-region.md). The property is inherited, so every descendant drags the window too. Carve interactive elements out with `app-region: no-drag`. Skathi also reads `-webkit-app-region` and its own `window-drag: move | none` as the same property.

<Demo
  id="title-bar/drag-region"
  caption="Dragging the window by its custom title bar, then double-clicking the bar to maximize and restore it."
/>

```vue title="DragTitleBar.vue"
<script setup lang="ts">
import { ref } from "vue";
import { appWindow } from "skathi:app";

const query = ref("");

function toggleTheme() {
  appWindow.theme = appWindow.theme === "dark" ? "light" : "dark";
}
</script>

<template>
  <div class="shell">
    <header class="titlebar">
      <span class="title">{{ appWindow.title }}</span>
      <input v-model="query" class="search" placeholder="Search notes" />
      <button class="theme" @click="toggleTheme">Theme</button>
    </header>
    <main class="content">
      <p>Drag the bar above to move the window. Double-click it to maximize.</p>
    </main>
  </div>
</template>

<style>
.shell {
  display: flex;
  flex-direction: column;
  height: 100%;
}
.titlebar {
  display: flex;
  align-items: center;
  gap: 12px;
  height: env(titlebar-area-height, 36px);
  width: env(titlebar-area-width, 100%);
  padding: 0 12px;
  app-region: drag;
  user-select: none;
}
.title {
  flex: 1;
  font-size: 12px;
}
.search,
.theme {
  app-region: no-drag;
}
.search {
  width: 220px;
}
.content {
  flex: 1;
  padding: 24px;
}
</style>
```

```svelte title="DragTitleBar.svelte"
<script lang="ts">
  import { appWindow } from "skathi:app";

  let query = $state("");

  function toggleTheme() {
    appWindow.theme = appWindow.theme === "dark" ? "light" : "dark";
  }
</script>

<div class="shell">
  <header class="titlebar">
    <span class="title">{appWindow.title}</span>
    <input bind:value={query} class="search" placeholder="Search notes" />
    <button class="theme" onclick={toggleTheme}>Theme</button>
  </header>
  <main class="content">
    <p>Drag the bar above to move the window. Double-click it to maximize.</p>
  </main>
</div>

<style>
  .shell {
    display: flex;
    flex-direction: column;
    height: 100%;
  }
  .titlebar {
    display: flex;
    align-items: center;
    gap: 12px;
    height: env(titlebar-area-height, 36px);
    width: env(titlebar-area-width, 100%);
    padding: 0 12px;
    app-region: drag;
    user-select: none;
  }
  .title {
    flex: 1;
    font-size: 12px;
  }
  .search,
  .theme {
    app-region: no-drag;
  }
  .search {
    width: 220px;
  }
  .content {
    flex: 1;
    padding: 24px;
  }
</style>
```

- `app-region: drag` on `.titlebar` makes the bar, the title text and any empty space between the controls move the window.
- `.search` and `.theme` are no-drag islands. A press on them reaches the element and does not start a move.
- `appWindow.title` is reactive, so the bar follows `document.title` without an event listener.

### Keep every control out of the drag region

Give each button, field, tab or menu inside the bar `app-region: no-drag`. Platforms disagree about a press on an interactive element that is still inside a drag region:

- **Windows:** Skathi still delivers the click to the element and prints a `window-drag/interactive` advisory. A browser or Electron would swallow it.
- **macOS and Linux:** the host takes the mouse-down to start the window move.

Mark the islands and the bar behaves the same everywhere. An element with `--window-control` is already carved out and needs no extra rule.

### Double-click and snap

On Windows a drag region is the OS caption: Windows answers the hit test with `HTCAPTION`. Double-clicking it maximizes and restores, dragging it to the top of the screen maximizes, and Aero Snap works as it does in any native app. Do not add a `dblclick` handler that calls [`appWindow.toggleMaximize()`](../window-api/toggle-maximize.md). The OS already does it.

On macOS the host handles the double-click and does what the user chose for a title bar double-click in System Settings, zoom or minimize. On Linux the host handles it and toggles maximize. With `"maximizable": false` or `"resizable": false`, a double-click does nothing.

If a drag region is not enough, for example on a custom canvas, [`appWindow.startDragging()`](../window-api/start-dragging.md) starts the platform's window move from a `pointerdown` handler, for the mouse and, on Windows, a finger alike (a finger's `mousedown` comes only after it lifts from a tap).

## Size the bar with env() and display-mode

The host publishes the title bar area as [`env(titlebar-area-x | -y | -width | -height)`](../css/function-env.md) and through [`navigator.windowControlsOverlay`](../web-platform/navigator-window-controls-overlay.md):

- `y` is 0. `x` is 0 on Windows and Linux, and by default 78 px on macOS, past the traffic lights.
- `width` is the window width minus the host's caption buttons when they are installed (138 px; see [`titleBarOverlay`](#use-the-host-caption-buttons)), and on macOS minus the current traffic light inset (78 px by default).
- `height` is `titleBarHeight`.

The values are defined only while the overlay is visible: `titleBarStyle` is `"hidden"`, the window is neither fullscreen nor minimized, and the [fallback title bar](#the-fallback-title-bar) has retired. At other times `env()` takes its fallback. Always write one, as in `height: env(titlebar-area-height, 36px)`.

[`@media (display-mode)`](../css/media-display-mode.md) tells you which case you are in:

| `display-mode`            | When                                   |
| ------------------------- | -------------------------------------- |
| `window-controls-overlay` | `titleBarStyle: "hidden"`, windowed    |
| `standalone`              | `titleBarStyle: "default"` (OS chrome) |
| `fullscreen`              | The window is fullscreen               |

```css
@media (display-mode: fullscreen) {
  .titlebar {
    display: none;
  }
}
@media (display-mode: standalone) {
  .titlebar {
    display: none;
  }
}
```

The first rule hides your bar in fullscreen, where the host also hides its caption buttons. The second lets the same stylesheet run under OS chrome, where your drag regions would do nothing.

From script, [`getTitlebarAreaRect()`](../window-api/get-titlebar-area-rect.md) returns the same rect and [`geometrychange`](../window-api/event-geometrychange.md) fires when it changes. The event fires for a change of width, scale, maximized or fullscreen state, `titleBarHeight`, the fallback strip or the host buttons. It does not fire for a height-only resize or for a minimize. [`appWindow.chrome`](../window-api/chrome.md) adds Skathi's own fields, such as `hostControls` and `displayMode`.

> **Note:** On macOS, `env(titlebar-area-x)` and `getTitlebarAreaRect().x` leave room for the traffic lights. Start your bar's content at `env(titlebar-area-x, 0px)` and it clears them; see [macOS](#macos).

## The fallback title bar

With [`titleBarFallback`](../window-api/config-window-title-bar-fallback.md) at its default of `true`, the host draws a strip above your app: a drag area with the current `document.title` in it, `titleBarHeight` tall. The strip retires for good on the first frame in which your app paints a drag region. That keeps a window movable while your app is still loading, or if it never draws a title bar of its own.

While the strip is up:

- `env(titlebar-area-*)` is undefined, so the fallbacks apply. For an app that paints its bar on the first frame, that is one frame.
- `navigator.windowControlsOverlay.visible` is `false`.
- `innerHeight` excludes the strip, and `appWindow.chrome.contentInset.top` is its height.

Set `"titleBarFallback": false` when your app always draws its own drag region. The rect is then real from the first frame. Under `titleBarStyle: "default"` the option is ignored with an advisory.

## Use the host caption buttons

[`titleBarOverlay`](../window-api/config-window-title-bar-overlay.md) installs minimize, maximize and close buttons drawn by the host, 3 × 46 px at the top-right, as tall as the title bar area. On Windows they are real caption buttons: the OS performs the action, and hovering maximize opens the Windows 11 snap layouts flyout. On Linux the host performs the action on mouse-up. `env(titlebar-area-width)` already leaves room for them, so lay your content out to that width and nothing will sit under them.

Set it in `sk.config.json` (`"titleBarOverlay": true` or an object), or at run time with [`appWindow.setTitleBarOverlay()`](../window-api/set-title-bar-overlay.md). On macOS the overlay is ignored with an advisory, since the traffic lights are the window's buttons there. The sample installs the buttons from script so it can skip macOS without the advisory.

<Demo
  id="title-bar/overlay"
  caption="Host-drawn caption buttons next to the app's tabs: hover, maximize and restore."
/>

```vue title="TabsTitleBar.vue"
<script setup lang="ts">
import { ref } from "vue";
import { appWindow } from "skathi:app";
import { os } from "skathi:os";

const tabs = ref(["Inbox", "Drafts", "Archive"]);
const active = ref("Inbox");

if (os.platform !== "darwin") appWindow.setTitleBarOverlay(true);
</script>

<template>
  <div class="shell">
    <header class="titlebar">
      <button v-for="tab in tabs" :key="tab" class="tab" :class="{ active: tab === active }" @click="active = tab">
        {{ tab }}
      </button>
      <button class="tab" @click="tabs.push(`Tab ${tabs.length + 1}`)">+</button>
    </header>
    <main class="content">{{ active }}</main>
  </div>
</template>

<style>
.shell {
  display: flex;
  flex-direction: column;
  height: 100%;
}
.titlebar {
  display: flex;
  align-items: flex-end;
  gap: 2px;
  height: env(titlebar-area-height, 40px);
  width: env(titlebar-area-width, 100%);
  padding-left: 8px;
  app-region: drag;
}
.tab {
  height: 32px;
  padding: 0 14px;
  border-radius: 8px 8px 0 0;
  font-size: 12px;
  app-region: no-drag;
}
.tab.active {
  background: #80808033;
}
.content {
  flex: 1;
  padding: 24px;
}
</style>
```

```svelte title="TabsTitleBar.svelte"
<script lang="ts">
  import { appWindow } from "skathi:app";
  import { os } from "skathi:os";

  const tabs = $state(["Inbox", "Drafts", "Archive"]);
  let active = $state("Inbox");

  if (os.platform !== "darwin") appWindow.setTitleBarOverlay(true);
</script>

<div class="shell">
  <header class="titlebar">
    {#each tabs as tab (tab)}
      <button class="tab" class:active={tab === active} onclick={() => (active = tab)}>{tab}</button>
    {/each}
    <button class="tab" onclick={() => tabs.push(`Tab ${tabs.length + 1}`)}>+</button>
  </header>
  <main class="content">{active}</main>
</div>

<style>
  .shell {
    display: flex;
    flex-direction: column;
    height: 100%;
  }
  .titlebar {
    display: flex;
    align-items: flex-end;
    gap: 2px;
    height: env(titlebar-area-height, 40px);
    width: env(titlebar-area-width, 100%);
    padding-left: 8px;
    app-region: drag;
  }
  .tab {
    height: 32px;
    padding: 0 14px;
    border-radius: 8px 8px 0 0;
    font-size: 12px;
    app-region: no-drag;
  }
  .tab.active {
    background: #80808033;
  }
  .content {
    flex: 1;
    padding: 24px;
  }
</style>
```

- Each tab is a no-drag island. The gaps between tabs and the space after the last one still drag the window.
- `setTitleBarOverlay(true)` installs the cluster with the default colors and resets custom ones. `false` or `null` removes it. Both fire `geometrychange`, and `appWindow.chrome.hostControls` reports the current state.
- The default glyph color follows the window's light or dark theme, `appWindow.theme` included: `#000000e0` in light, `#ffffffe0` in dark. So does the hover color of minimize and maximize; close turns `#c42b1c`.
- `setTitleBarOverlay({ color, symbolColor })` installs the cluster or updates it with your own colors. Colors are hex only: `#rgb`, `#rrggbb` or `#rrggbbaa`. A named color or `rgb()` is refused with an advisory.

## Draw your own caption buttons

To style the buttons yourself, give any element [`--window-control`](../css/window-control.md) with the value `minimize`, `maximize` or `close`. On Windows the element then answers the OS hit test as that caption button: the OS performs the action, and `maximize` shows the snap layouts flyout on hover. On macOS and Linux the host performs the action on mouse-up. Everywhere, `close` is a user close that dispatches [`close-requested`](../window-api/event-close-requested.md), then `beforeunload` and `pagehide`. The element is implicitly no-drag.

```vue title="CaptionButtons.vue"
<script setup lang="ts">
import { appWindow } from "skathi:app";
</script>

<template>
  <header class="titlebar">
    <span class="title">{{ appWindow.title }}</span>
    <div class="controls">
      <div class="ctl min" title="Minimize">–</div>
      <div class="ctl max" :title="appWindow.isMaximized() ? 'Restore' : 'Maximize'">
        {{ appWindow.isMaximized() ? "❐" : "□" }}
      </div>
      <div class="ctl close" title="Close">✕</div>
    </div>
  </header>
</template>

<style>
.titlebar {
  display: flex;
  align-items: center;
  height: env(titlebar-area-height, 36px);
  app-region: drag;
  user-select: none;
}
.title {
  flex: 1;
  padding-left: 12px;
  font-size: 12px;
}
.controls {
  display: flex;
  height: 100%;
}
.ctl {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 46px;
  height: 100%;
  font-size: 12px;
}
.ctl:hover {
  background: #80808026;
}
.min {
  --window-control: minimize;
}
.max {
  --window-control: maximize;
}
.close {
  --window-control: close;
}
.close:hover {
  background: #c42b1c;
  color: #ffffff;
}
</style>
```

```svelte title="CaptionButtons.svelte"
<script lang="ts">
  import { appWindow } from "skathi:app";
</script>

<header class="titlebar">
  <span class="title">{appWindow.title}</span>
  <div class="controls">
    <div class="ctl min" title="Minimize">–</div>
    <div class="ctl max" title={appWindow.isMaximized() ? "Restore" : "Maximize"}>
      {appWindow.isMaximized() ? "❐" : "□"}
    </div>
    <div class="ctl close" title="Close">✕</div>
  </div>
</header>

<style>
  .titlebar {
    display: flex;
    align-items: center;
    height: env(titlebar-area-height, 36px);
    app-region: drag;
    user-select: none;
  }
  .title {
    flex: 1;
    padding-left: 12px;
    font-size: 12px;
  }
  .controls {
    display: flex;
    height: 100%;
  }
  .ctl {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 46px;
    height: 100%;
    font-size: 12px;
  }
  .ctl:hover {
    background: #80808026;
  }
  .min {
    --window-control: minimize;
  }
  .max {
    --window-control: maximize;
  }
  .close {
    --window-control: close;
  }
  .close:hover {
    background: #c42b1c;
    color: #ffffff;
  }
</style>
```

- No click handlers. The OS acts on the non-client click, and Skathi also forwards that click into the tree, so a handler on the same element makes the window act twice. Skathi prints a `window-control/double-action` advisory when it sees both.
- A click from code, such as `el.click()` on the element or on a child of it, performs the action as a real press does.
- `appWindow.isMaximized()` is reactive, so the maximize glyph and tooltip follow the window state with no listener.
- The title bar uses no `env(titlebar-area-width)` here, because there is no host cluster to leave room for.
- The buttons respect [`resizable`](../window-api/config-window-resizable.md), [`minimizable`](../window-api/config-window-minimizable.md) and [`maximizable`](../window-api/config-window-maximizable.md). On Windows, with `"resizable": false` the maximize element becomes caption (it drags) instead of a button.
- On macOS the traffic lights are already the window's buttons, so most apps draw none of their own there.

## Resize a frameless window by its edges

A `"hidden"` window keeps its resize edges, so there is nothing to build. What you do write is a layout that reflows as the window changes size, and a minimum size in `sk.config.json`.

<Demo
  id="title-bar/edge-resize"
  caption="Resizing a frameless window by its edge; the sidebar collapses at a breakpoint as the layout reflows."
/>

```vue title="ResizableLayout.vue"
<script setup lang="ts">
import { ref } from "vue";

const folders = ["Inbox", "Drafts", "Sent", "Archive"];
const current = ref("Inbox");
</script>

<template>
  <div class="shell">
    <header class="titlebar">Mail</header>
    <div class="body">
      <nav class="sidebar">
        <div v-for="f in folders" :key="f" class="folder" :class="{ on: f === current }" @click="current = f">
          {{ f }}
        </div>
      </nav>
      <main class="list">{{ current }}</main>
    </div>
  </div>
</template>

<style>
.shell {
  display: flex;
  flex-direction: column;
  height: 100%;
}
.titlebar {
  display: flex;
  align-items: center;
  height: env(titlebar-area-height, 36px);
  padding-left: 12px;
  font-size: 12px;
  app-region: drag;
}
.body {
  flex: 1;
  display: flex;
  min-height: 0;
}
.sidebar {
  width: 200px;
  padding: 8px;
  border-right: 1px solid #80808040;
}
.folder {
  padding: 6px 10px;
  border-radius: 6px;
}
.folder.on {
  background: #80808033;
}
.list {
  flex: 1;
  padding: 16px;
}
@media (max-width: 640px) {
  .sidebar {
    display: none;
  }
}
</style>
```

```svelte title="ResizableLayout.svelte"
<script lang="ts">
  const folders = ["Inbox", "Drafts", "Sent", "Archive"];
  let current = $state("Inbox");
</script>

<div class="shell">
  <header class="titlebar">Mail</header>
  <div class="body">
    <nav class="sidebar">
      {#each folders as f (f)}
        <button class="folder" class:on={f === current} onclick={() => (current = f)}>{f}</button>
      {/each}
    </nav>
    <main class="list">{current}</main>
  </div>
</div>

<style>
  .shell {
    display: flex;
    flex-direction: column;
    height: 100%;
  }
  .titlebar {
    display: flex;
    align-items: center;
    height: env(titlebar-area-height, 36px);
    padding-left: 12px;
    font-size: 12px;
    app-region: drag;
  }
  .body {
    flex: 1;
    display: flex;
    min-height: 0;
  }
  .sidebar {
    width: 200px;
    padding: 8px;
    border-right: 1px solid #80808040;
  }
  .folder {
    display: block;
    width: 100%;
    padding: 6px 10px;
    border-radius: 6px;
    text-align: left;
  }
  .folder.on {
    background: #80808033;
  }
  .list {
    flex: 1;
    padding: 16px;
  }
  @media (max-width: 640px) {
    .sidebar {
      display: none;
    }
  }
</style>
```

Where the edges are depends on the OS:

- **Windows:** the window keeps its OS resize frame on all four edges; on the left, right and bottom it lies just outside the visible edge. Along the top edge the host answers the resize hit test before your drag region, so the top few pixels of the title bar resize the window rather than move it. There is no top band while the window is maximized.
- **macOS:** AppKit resizes the window from its edges as usual.
- **Linux:** with client-side decorations the host adds 6 px resize strips on each edge and corner, except while the window is maximized, fullscreen or tiled. When the compositor draws server-side decorations, the host leaves resizing to it.

`"resizable": false` removes the edges on every OS. On Linux it also removes the host strips and fixes the window's size for the window manager.

### Resize strips

On Windows, only the top resize band lies inside the window. The left, right and bottom bands are the invisible frame just outside the visible edge, so a press a few pixels inside those edges reaches your page.

On macOS, AppKit shows its resize cursors when the app is active. To keep them visible on a floating panel while another app is active, draw strips inside the client area. Set a CSS cursor on each strip and call [`appWindow.startResizeDragging()`](../window-api/start-resize-dragging.md) on `pointerdown`. The same strips work on Windows and Linux.

```vue
<script setup lang="ts">
import { appWindow } from "skathi:app";
</script>

<template>
  <div class="strip west" @pointerdown="appWindow.startResizeDragging('West')" />
  <div class="strip east" @pointerdown="appWindow.startResizeDragging('East')" />
  <div class="strip south" @pointerdown="appWindow.startResizeDragging('South')" />
  <div class="strip corner" @pointerdown="appWindow.startResizeDragging('SouthEast')" />
</template>

<style scoped>
.strip {
  position: fixed;
}
.west,
.east {
  top: 10px;
  bottom: 10px;
  width: 5px;
  cursor: ew-resize;
}
.west {
  left: 0;
}
.east {
  right: 0;
}
.south {
  left: 10px;
  right: 10px;
  bottom: 0;
  height: 5px;
  cursor: ns-resize;
}
.corner {
  right: 0;
  bottom: 0;
  width: 10px;
  height: 10px;
  cursor: nwse-resize;
}
</style>
```

- The direction is Tauri's: `North`, `NorthEast`, `East`, `SouthEast`, `South`, `SouthWest`, `West` or `NorthWest`. Without one, the edge nearest the pointer is used: a corner within 8 CSS px of two edges, otherwise the closer edge.
- The resize follows the mouse until the button is released, with the minimum and maximum size and the aspect ratio applied. The page keeps running meanwhile.
- A maximized or fullscreen window does not resize, and neither does one with `"resizable": false`. Hide the strips in those states.
- On Linux the window manager handles the resize. On macOS Skathi follows the left mouse button from the press in the main window to release. The page controls the cursor only inside the window.

[`minWidth`](../window-api/config-window-min-width.md) and [`minHeight`](../window-api/config-window-min-height.md) each work alone. On Windows a `minWidth` above 500 also advises that snap layouts will refuse the window. Skathi has no maximum size option.

## Platform behavior

| Feature                                   | Windows                                    | macOS                                       | Linux                                        |
| ----------------------------------------- | ------------------------------------------ | ------------------------------------------- | -------------------------------------------- |
| `titleBarStyle: "hidden"`                 | Supported                                  | Supported; the traffic lights stay          | Supported: the host draws client-side chrome |
| `app-region` drag                         | OS caption: move, double-click, snap       | Host move; double-click per System Settings | Host move; double-click toggles maximize     |
| `--window-control`                        | OS caption buttons, snap layouts flyout    | Acts on mouse-up                            | Acts on mouse-up                             |
| `titleBarOverlay` buttons                 | Supported                                  | Ignored, with an advisory                   | Supported                                    |
| `env(titlebar-area-*)`, `display-mode`    | Supported                                  | Supported; `x` starts past the lights       | Supported                                    |
| Edge resizing                             | OS frame, plus a host band on the top edge | AppKit                                      | Host strips (client-side decorations)        |
| `resizable`, `minimizable`, `maximizable` | Supported                                  | Supported                                   | Supported                                    |
| `startDragging()`                         | Supported                                  | Supported                                   | Supported                                    |
| `startResizeDragging()`                   | Supported                                  | Supported                                   | Supported                                    |

### macOS

With `"hidden"` the title bar is transparent and your content runs under it. AppKit's traffic lights stay. Skathi places them 12 px from the left edge and centers them vertically in `titleBarHeight`, once, when the window is created.

AppKit draws the traffic lights for the window's appearance, which follows [`appWindow.theme`](../window-api/theme.md). The lights of an inactive window are blended into the bar for a light or a dark one, so a dark bar on a Mac in light mode wants `"dark"`: set [`window.theme`](../window-api/config-window-theme.md) in `sk.config.json` so it holds from the first frame.

Your `app-region` areas move the window and `--window-control` elements act on mouse-up, as on Linux. The band at the top where AppKit's own title bar would be does not drag the window; only your drag regions do. The host caption cluster from `titleBarOverlay` is ignored with an advisory: the traffic lights are the window's buttons.

`env(titlebar-area-x)` starts past the traffic lights (78 px by default), and `env(titlebar-area-width)` subtracts the current inset from the window width, so a bar laid out with them clears the lights on every OS:

```vue title="MacTitleBar.vue"
<script setup lang="ts">
import { appWindow } from "skathi:app";
</script>

<template>
  <header class="titlebar">{{ appWindow.title }}</header>
</template>

<style>
.titlebar {
  display: flex;
  align-items: center;
  height: env(titlebar-area-height, 36px);
  padding-left: calc(env(titlebar-area-x, 0px) + 12px);
  app-region: drag;
}
</style>
```

```svelte title="MacTitleBar.svelte"
<script lang="ts">
  import { appWindow } from "skathi:app";
</script>

<header class="titlebar">{appWindow.title}</header>

<style>
  .titlebar {
    display: flex;
    align-items: center;
    height: env(titlebar-area-height, 36px);
    padding-left: calc(env(titlebar-area-x, 0px) + 12px);
    app-region: drag;
  }
</style>
```

`appWindow.chrome.hostControls` is `true` on macOS while the traffic lights are shown, so a bar that draws its own buttons only when `hostControls` is `false` draws none there. It turns `false`, with `geometrychange`, while `setWindowButtonsVisible(false)` hides the lights.

The host installs the standard menu bar: Quit (⌘Q), Hide (⌘H), Close Window (⌘W), Enter Full Screen (⌃⌘F), Minimize (⌘M) and Zoom. Close Window is a close request like the red button's, and Quit is the Dock's Quit. A page that calls `preventDefault()` on the keydown keeps the shortcut for itself. An embedder that installs its own menus turns this off with `Builder::app_menu(false)`.

### Linux

On Linux the host draws the chrome itself. It moves the window from your drag regions, acts on `--window-control` and the `titleBarOverlay` buttons on mouse-up, and draws the resize strips. A `close` from them is a user close: `close-requested`, `beforeunload` and `pagehide` run as on Windows, so an app can still hide to the tray. See [Closing and running in the background](closing-and-background.md).

## Pitfalls

- **Under OS chrome nothing works.** With `titleBarStyle: "default"`, `app-region`, `--window-control` and `setTitleBarOverlay()` are inert and print advisories. Hide the custom bar with `@media (display-mode: standalone)`.
- **A click handler on a `--window-control` element acts twice** on Windows. Use one or the other.
- **`appWindow.chrome.titleBarHeight` is not the configured height.** It is the height of the visible overlay area, and it reads 0 in fullscreen, while minimized and while the fallback strip is up.
- **`getTitlebarAreaRect()` returns a plain object** with the `DOMRect` fields, not a `DOMRect` instance.
- **Window state reads can lag a frame.** Verbs called inside a window event handler apply on the next frame. Read state reactively in the template rather than right after a verb.

## See also

- [Windows](windows.md): window state, theme and backdrop, fullscreen.
- [Pop-out windows](pop-out-windows.md): a pop-out with `chrome="hidden"` draws its own caption the same way.
- [Closing and running in the background](closing-and-background.md): what the close button triggers.
- Reference: [`titleBarStyle`](../window-api/config-window-title-bar-style.md), [`titleBarHeight`](../window-api/config-window-title-bar-height.md), [`titleBarFallback`](../window-api/config-window-title-bar-fallback.md), [`titleBarOverlay`](../window-api/config-window-title-bar-overlay.md), [`setTitleBarOverlay()`](../window-api/set-title-bar-overlay.md), [`appWindow.chrome`](../window-api/chrome.md), [`app-region`](../window-api/app-region.md), [`--window-control`](../window-api/window-control.md), [`env(titlebar-area-*)`](../window-api/env-titlebar-area.md), [`display-mode`](../window-api/display-mode.md), [`navigator.windowControlsOverlay`](../window-api/window-controls-overlay.md), [`geometrychange`](../window-api/event-geometrychange.md), [`toggleMaximize()`](../window-api/toggle-maximize.md), [`startDragging()`](../window-api/start-dragging.md), [`startResizeDragging()`](../window-api/start-resize-dragging.md).
- CSS: [`app-region`](../css/app-region.md), [`--window-control`](../css/window-control.md), [`env()`](../css/function-env.md), [`display-mode`](../css/media-display-mode.md).
