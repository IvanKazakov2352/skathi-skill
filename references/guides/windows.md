# Windows

> The main window from launch to quit, how to configure it, change its state, react to it and remember it, on Windows, macOS and Linux.

Source: https://skathi.land/guides/windows/


Every Skathi app has one main window, and `appWindow` is how your code talks to it. This guide follows that window from launch to quit. It shows where each setting belongs, how to minimize, maximize, pin and fullscreen the window, how to keep the UI in step with its state, and how to bring it back at the same size next time. Under Wayland on Linux, the compositor keeps an app from placing, hiding or pinning its own window, and each section says what that changes.

## The main window

A Skathi app has one JavaScript realm, one Vue or Svelte app and one element tree. The main window paints that tree. Pop-out windows (`<SkWindow>`) paint parts of the same tree, so they share state with the main window without messaging.

[`appWindow`](../window-api/app-window.md) addresses the main window even in a pop-out's event handler, unless you pass a pop-out id to [`setFinalColorParams()`](../window-api/set-final-color-params.md). The web globals `innerWidth`, `screenX`, `devicePixelRatio`, `screen`, `matchMedia()` and `document.title` all describe the main window.

```ts
import { getCurrentWindow } from "@skathi-native/runtime";
import { appWindow } from "skathi:app";

appWindow.title = "Notes";
console.log(getCurrentWindow() === appWindow);
```

[`getCurrentWindow()`](../window-api/get-current-window.md) returns `appWindow` so that code ported from Tauri runs unchanged. It never returns a pop-out; pop-outs have no handle object.

Every `appWindow` verb is synchronous and returns `undefined`. There are no promises to await: the call is applied in the current frame, or queued to the top of the next one.

## The lifecycle, from launch to quit

1. **Launch.** With [`"singleInstance": true`](../window-api/config-single-instance.md), a second launch hands its arguments to the running copy and exits without opening a window.
2. **Create.** The host reads the `window` block of `sk.config.json` and creates the window at that size and in its place: centred on the primary display unless [`x`, `y` and `monitor`](#start-position-and-monitor) say otherwise. On Windows and macOS, the host keeps the window hidden during setup. Wayland maps the window when the compositor receives its first buffer.
3. **Run your bundle.** `appWindow` already works at the top level of `main.ts`. Reads return the initial state; verbs are queued and applied at the top of the first frame. [`DOMContentLoaded` and `load`](../window-api/event-load.md) fire once, after the bundle has run.
4. **First frame.** The queued verbs are applied and window `resize` fires once. On Windows the host paints the first styled frame and only then shows the window, so there is no blank flash.
5. **Running.** State changes arrive as events and as reactive reads, covered in [Reactive reads and events](#reactive-reads-and-events).
6. **Close.** The user's close runs `close-requested`, then `beforeunload`, then `pagehide`. If nothing cancels it, every window of the app hides at once and pop-outs close.
7. **Quit.** Closing the main window quits the app on every OS, macOS included. localStorage, cookies and IndexedDB are flushed, and a 4-second deadline ends the process.

Steps 6 and 7 have their own guide: [Closing, hiding and quitting](closing-and-background.md).

> **Tip:** Because verbs called at the top level of `main.ts` run before the window is revealed on Windows, a call such as `appWindow.maximize()` there makes the window appear maximized, not jump to it.

## Configure the window

There are three places to shape the window. They are not interchangeable: some settings exist only at creation time.

### sk.config.json

The [`window` block](../window-api/config-window.md) is read once, before the window exists. It sets the initial size and minimum, the title bar style and whether the window can be resized, minimized or maximized. Changing it takes a restart.

```json
{
  "name": "notes",
  "productName": "Notes",
  "window": {
    "title": "Notes",
    "width": 960,
    "height": 640,
    "minWidth": 480,
    "minHeight": 320,
    "titleBarStyle": "default",
    "backdrop": "mica",
    "resizable": true
  }
}
```

The default `titleBarStyle` is `"hidden"`: your app draws its own title bar. This example asks for the OS caption instead. The [custom title bar guide](custom-title-bar.md) covers the hidden style.

[`minWidth`](../window-api/config-window-min-width.md) and [`minHeight`](../window-api/config-window-min-height.md) each work alone; the other side is then not limited.

### Start position and monitor

[`x` and `y`](../window-api/config-window-x.md) place the window when it is created, so it never shows at a default spot first. They are CSS px from the top-left corner of the monitor's work area, the part of the screen the taskbar or Dock leaves free. [`monitor`](../window-api/config-window-monitor.md) picks the monitor: `"primary"` (the default), `"cursor"` for the one under the mouse pointer, or an index from `0`.

```json
{
  "window": { "width": 420, "height": 640, "x": 24, "y": 24, "monitor": "cursor" }
}
```

- An axis without a value is centred, so `{ "y": 0 }` opens at the top, centred horizontally. With neither, the window opens centred, which is what [`center: true`](../window-api/config-window-center.md) also says. `center: true` together with `x` or `y` centres the window and warns.
- The window is kept inside the work area: an `x` past the right edge puts it against that edge, and a window larger than the work area is shrunk to fit. With `titleBarStyle: "default"` the OS caption stays on screen too.
- On Windows each monitor's own scale is used, so `x: 24` is 24 CSS px on a 100 % monitor and on a 200 % one alike.
- An index past the last monitor opens on the primary one and prints an advisory. Monitor indices follow the OS's own order, the same order as `<SkWindow :monitor>`.
- `"cursor"` is read on Windows only. On macOS and Linux the window opens on the primary monitor and an advisory says so. Under Wayland the compositor places the window and ignores `x` and `y`.

### defineWindow

[`defineWindow()`](../window-api/define-window.md) is a convenience for the settings that can change at runtime. It runs when your bundle runs, after the window exists, and applies each key through the same setter a runtime call would use.

```ts title="main.ts" focus=4
import { createApp, defineWindow } from "@skathi-native/runtime";
import App from "./App.vue";

defineWindow({ title: "Notes", backdrop: "acrylic", alwaysOnTop: false });

createApp(App).mount();
```

A Svelte app calls `defineWindow` the same way, and `mount(App)` instead of `createApp(App).mount()`.

`defineWindow` accepts `title`, `backdrop`, `theme`, `alwaysOnTop`, `hdrOutput`, `corner`, `visibleOnAllWorkspaces`, `opacity`, `titleBarHeight` and `titleBarOverlay`. Set creation-time options such as `width` and `resizable` in `sk.config.json`. Passing one to `defineWindow` prints an advisory. An unknown key prints the list of accepted keys.

### Runtime calls

Everything else is a property or method of `appWindow`, plus the web globals. Changes made inside an input handler apply at once; changes made elsewhere apply at the next frame.

### Which layer sets what

| Setting                             | `sk.config.json`                          | `defineWindow` | At runtime                                                   |
| ----------------------------------- | ----------------------------------------- | -------------- | ------------------------------------------------------------ |
| Title                               | `title`                                   | yes            | [`appWindow.title`](../window-api/title.md), `document.title`    |
| Initial size                        | `width`, `height`                         | no             | [`setContentBounds()`](../window-api/set-content-bounds.md)      |
| Minimum size                        | `minWidth`, `minHeight`                   | no             | [`setMinSize()`](../window-api/set-min-size.md)                  |
| Resizable, minimizable, maximizable | `resizable`, `minimizable`, `maximizable` | no             | no                                                           |
| Title bar style and fallback strip  | `titleBarStyle`, `titleBarFallback`       | no             | no                                                           |
| Title bar height and host buttons   | `titleBarHeight`, `titleBarOverlay`       | yes            | [`setTitleBarOverlay()`](../window-api/set-title-bar-overlay.md) |
| Backdrop                            | `backdrop`                                | yes            | [`appWindow.backdrop`](../window-api/backdrop.md)                |
| Always on top                       | `alwaysOnTop`                             | yes            | [`appWindow.alwaysOnTop`](../window-api/always-on-top.md)        |
| HDR target without a surface        | `hdrOutput`                               | yes            | [`appWindow.hdrOutput`](../window-api/hdr-output.md)             |
| Corner radius (Windows 11)          | `corner`                                  | yes            | [`appWindow.corner`](../window-api/corner.md)                    |
| `window.focus()` raises             | `focus: "raise"`                          | no             | no                                                           |
| Theme                               | `theme`                                   | yes            | [`appWindow.theme`](../window-api/theme.md)                      |
| Start position and monitor          | `x`, `y`, `center`, `monitor`             | no             | [`setBounds()`](../window-api/set-bounds.md)                     |
| Maximized, fullscreen               | none                                      | no             | `maximize()`, `setFullscreen()` at startup                   |

[`frame: false`](../window-api/config-window-frame.md) does less than its name suggests: it prints an advisory and does nothing. Use `titleBarStyle` instead.

For development, `SK_WINDOW=1280x800` overrides the configured size without editing the config.

## Size, position and state

### Minimize, maximize and restore

<Demo
  id="windows/state-verbs"
  caption="An in-app toolbar minimizes, maximizes and restores the window while the state label follows it."
/>

```vue title="WindowState.vue"
<script setup lang="ts">
import { computed } from "vue";
import { appWindow } from "skathi:app";

const state = computed(() => {
  if (appWindow.isFullscreen()) return "fullscreen";
  if (appWindow.isMinimized()) return "minimized";
  return appWindow.isMaximized() ? "maximized" : "normal";
});
</script>

<template>
  <div class="toolbar">
    <button class="btn" @click="appWindow.minimize()">Minimize</button>
    <button class="btn" @click="appWindow.maximize()">Maximize</button>
    <button class="btn" @click="appWindow.unmaximize()">Restore</button>
    <button class="btn" @click="appWindow.toggleMaximize()">Toggle</button>
    <span class="state">State: {{ state }}</span>
  </div>
</template>

<style scoped>
.toolbar {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px;
}
.btn {
  padding: 6px 12px;
  border-radius: 6px;
  background: #ffffff14;
  color: #f3f3f3;
}
.state {
  margin-left: auto;
  font-size: 12px;
  color: #ffffffb0;
}
</style>
```

```svelte title="WindowState.svelte"
<script lang="ts">
  import { appWindow } from "skathi:app";

  const state = $derived.by(() => {
    if (appWindow.isFullscreen()) return "fullscreen";
    if (appWindow.isMinimized()) return "minimized";
    return appWindow.isMaximized() ? "maximized" : "normal";
  });
</script>

<div class="toolbar">
  <button class="btn" onclick={() => appWindow.minimize()}>Minimize</button>
  <button class="btn" onclick={() => appWindow.maximize()}>Maximize</button>
  <button class="btn" onclick={() => appWindow.unmaximize()}>Restore</button>
  <button class="btn" onclick={() => appWindow.toggleMaximize()}>Toggle</button>
  <span class="state">State: {state}</span>
</div>

<style>
  .toolbar {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 12px;
  }
  .btn {
    padding: 6px 12px;
    border-radius: 6px;
    background: #ffffff14;
    color: #f3f3f3;
  }
  .state {
    margin-left: auto;
    font-size: 12px;
    color: #ffffffb0;
  }
</style>
```

The `computed` re-runs on its own: `appWindow` reads such as `isMaximized()` are reactive in templates, `computed` and `watch`. In Svelte the same reads are reactive in markup, `$derived` and `$effect`, so the `$derived` re-runs the same way. You never poll them.

- [`minimize()`](../window-api/minimize.md) and [`maximize()`](../window-api/maximize.md) ask the OS to change the state. Calling `maximize()` twice is harmless: it never toggles.
- [`unmaximize()`](../window-api/unmaximize.md) and its alias [`restore()`](../window-api/restore.md) restore from maximized, and also from minimized.
- [`toggleMaximize()`](../window-api/toggle-maximize.md) maximizes a normal window and restores a maximized one.

On macOS, maximized means zoomed: `maximize()` zooms the window and `isMaximized()` is `true` while it is zoomed.

> **Note:** Under Wayland on Linux, the compositor does not report a minimized window. There, `isMinimized()` stays `false`, the `minimize` and `restore` events do not fire, and `restore()` cannot bring a window back from minimized.

### Fullscreen

<Demo id="windows/fullscreen" caption="A button enters fullscreen, and both the button and the Escape key leave it." />

```vue title="Fullscreen.vue"
<script setup lang="ts">
import { appWindow } from "skathi:app";

function toggleFullscreen() {
  if (document.fullscreenElement) void document.exitFullscreen();
  else void document.documentElement.requestFullscreen();
}
</script>

<template>
  <div class="player">
    <button class="btn" @click="toggleFullscreen">
      {{ appWindow.isFullscreen() ? "Leave fullscreen" : "Fullscreen" }}
    </button>
    <p class="hint">Press Escape to leave.</p>
  </div>
</template>

<style scoped>
.player {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
  height: 100%;
}
.btn {
  padding: 8px 16px;
  border-radius: 6px;
  background: #ffffff14;
  color: #f3f3f3;
}
.hint {
  font-size: 12px;
  color: #ffffff90;
}
</style>
```

```svelte title="Fullscreen.svelte"
<script lang="ts">
  import { appWindow } from "skathi:app";

  function toggleFullscreen() {
    if (document.fullscreenElement) void document.exitFullscreen();
    else void document.documentElement.requestFullscreen();
  }
</script>

<div class="player">
  <button class="btn" onclick={toggleFullscreen}>
    {appWindow.isFullscreen() ? "Leave fullscreen" : "Fullscreen"}
  </button>
  <p class="hint">Press Escape to leave.</p>
</div>

<style>
  .player {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 8px;
    height: 100%;
  }
  .btn {
    padding: 8px 16px;
    border-radius: 6px;
    background: #ffffff14;
    color: #f3f3f3;
  }
  .hint {
    font-size: 12px;
    color: #ffffff90;
  }
</style>
```

There are two ways into fullscreen, and they differ in how the user gets out:

| Route                                                            | Escape leaves it | `document.fullscreenElement` | Typical use                      |
| ---------------------------------------------------------------- | ---------------- | ---------------------------- | -------------------------------- |
| [`element.requestFullscreen()`](../window-api/request-fullscreen.md) | yes              | the element                  | a video, a slide, the whole page |
| [`appWindow.setFullscreen(true)`](../window-api/set-fullscreen.md)   | no               | `null`                       | a kiosk mode the app controls    |

- Escape and [`document.exitFullscreen()`](../window-api/exit-fullscreen.md) only undo element fullscreen. Leave window fullscreen with `appWindow.setFullscreen(false)`.
- Unlike in a browser, `requestFullscreen()` needs no click first. It rejects with a `TypeError` instead of firing `fullscreenerror`.
- On Windows, leaving fullscreen restores the exact earlier rect, maximized or not, on any monitor. On macOS fullscreen is native: an animated, separate Space. On Linux the window manager decides.
- [`isFullscreen()`](../window-api/is-fullscreen.md) covers both routes, and the main window's [`fullscreenchange`](../window-api/event-fullscreenchange.md) event fires for both.

While fullscreen, `@media (display-mode: fullscreen)` matches and `env(titlebar-area-*)` is undefined, so a custom title bar can hide itself with CSS alone.

### Always on top

<Demo
  id="windows/always-on-top"
  caption="A Pin toggle keeps a small notes window above another window brought to the front."
/>

```vue title="PinnedNotes.vue"
<script setup lang="ts">
import { ref } from "vue";
import { appWindow } from "skathi:app";

const note = ref(localStorage.getItem("note") ?? "");
const save = () => localStorage.setItem("note", note.value);
const togglePin = () => (appWindow.alwaysOnTop = !appWindow.alwaysOnTop);
</script>

<template>
  <div class="notes">
    <div class="bar">
      <span class="title">Notes</span>
      <button class="pin" :class="{ on: appWindow.alwaysOnTop }" @click="togglePin">
        {{ appWindow.alwaysOnTop ? "Pinned" : "Pin" }}
      </button>
    </div>
    <textarea v-model="note" class="text" @input="save" />
  </div>
</template>

<style scoped>
.notes {
  display: flex;
  flex-direction: column;
  height: 100%;
}
.bar {
  display: flex;
  align-items: center;
  padding: 8px 12px;
}
.title {
  flex: 1;
  font-size: 13px;
}
.pin {
  padding: 4px 10px;
  border-radius: 6px;
  background: #ffffff14;
}
.pin.on {
  background: #4cc2ff;
  color: #000000;
}
.text {
  flex: 1;
  margin: 0 12px 12px;
}
</style>
```

```svelte title="PinnedNotes.svelte"
<script lang="ts">
  import { appWindow } from "skathi:app";

  let note = $state(localStorage.getItem("note") ?? "");
  const save = () => localStorage.setItem("note", note);
  const togglePin = () => (appWindow.alwaysOnTop = !appWindow.alwaysOnTop);
</script>

<div class="notes">
  <div class="bar">
    <span class="title">Notes</span>
    <button class="pin" class:on={appWindow.alwaysOnTop} onclick={togglePin}>
      {appWindow.alwaysOnTop ? "Pinned" : "Pin"}
    </button>
  </div>
  <textarea bind:value={note} class="text" oninput={save}></textarea>
</div>

<style>
  .notes {
    display: flex;
    flex-direction: column;
    height: 100%;
  }
  .bar {
    display: flex;
    align-items: center;
    padding: 8px 12px;
  }
  .title {
    flex: 1;
    font-size: 13px;
  }
  .pin {
    padding: 4px 10px;
    border-radius: 6px;
    background: #ffffff14;
  }
  .pin.on {
    background: #4cc2ff;
    color: #000000;
  }
  .text {
    flex: 1;
    margin: 0 12px 12px;
  }
</style>
```

[`appWindow.alwaysOnTop`](../window-api/always-on-top.md) keeps the window above other apps' windows without taking focus. Set `"alwaysOnTop": true` in the `window` block to start pinned.

> **Note:** Under Wayland on Linux, an app cannot keep its window on top. Setting `alwaysOnTop` there prints an advisory and the getter stays `false`, so the button above keeps reading "Pin".

### HDR output

A window draws in 8 bits until something in it needs more. [`appWindow.hdrOutput`](../window-api/hdr-output.md) asks for an HDR target outright, and `"hdrOutput": true` in the `window` block starts the window that way:

```ts
import { appWindow } from "skathi:app";

appWindow.hdrOutput = true;
```

It is a request. On an SDR display the window stays 8-bit and switches when the user turns HDR on. Setting it back to `false` returns the window to 8 bits two seconds later, unless a half-float [`<sk-surface>`](../elements/sk-surface.md) still needs HDR. An HDR window takes about three times the memory of an 8-bit one for its target, so ask only while there is something bright to show.

While the window draws HDR, the page's own colors can go above SDR white:

```css
.spark {
  background: color(srgb-linear 4 4 4); /* four times SDR white */
}

.sidebar {
  dynamic-range-limit: standard; /* nothing in here goes above white */
}
```

- `color(srgb …)` and `color(srgb-linear …)` keep channels above 1, up to 16 times SDR white. Every other form of a color clips at white, and `sk check` reports one that was written brighter as SK4009.
- [`dynamic-range-limit`](../css/dynamic-range-limit.md) bounds an element and what is in it: `standard` holds it at SDR white, `constrained` at twice that, and `no-limit`, the initial value, lets it reach what the display has.
- The display's current headroom bounds the whole window, so nothing is brighter than the system allows at that moment.
- A bright color does not switch the window by itself. Without `hdrOutput` or a half-float surface it paints as SDR white.

To adjust the finished frame in SDR or HDR, use [`finalColor`](final-color.md). Its `ctx.hdr` reports the mode the window is drawing in.

> **Note:** On Linux a window draws SDR, and `hdrOutput` changes nothing there.

### Corner radius

Windows 11 rounds a window's corners by about 8 px. [`appWindow.corner`](../window-api/corner.md) picks another of the system's corners by name, or a radius of your own in CSS px:

```ts
import { appWindow } from "skathi:app";

appWindow.backdrop = "none";
appWindow.corner = 20;
```

The whole window is cut to the radius with a soft edge: the page and every `<sk-layer>` and video in it. The shadow and the thin border follow. Maximized, snapped and fullscreen windows are square, and the radius returns when the window is restored.

A radius needs a hidden title bar and a `backdrop` of `"transparent"` or `"none"`. The system draws `mica` and `acrylic` behind the window and does not cut them, so with those the window keeps the system's round corner and prints an advisory.

### Move and resize

| Call                                                        | Rect                  | Windows, macOS, Linux | Linux under Wayland         |
| ----------------------------------------------------------- | --------------------- | --------------------- | --------------------------- |
| [`setBounds(rect)`](../window-api/set-bounds.md)                | outer, frame included | moves and resizes     | resizes; cannot move        |
| [`setContentBounds(rect)`](../window-api/set-content-bounds.md) | client area           | moves and resizes     | resizes; cannot move        |
| [`window.resizeTo(w, h)`](../window-api/resize-to.md)           | outer                 | resizes               | resizes                     |
| [`window.moveTo(x, y)`](../window-api/move-to.md)               | outer                 | moves                 | does nothing, with advisory |
| [`center()`](../window-api/center.md)                           | outer                 | centres               | does nothing, with advisory |

Both `setBounds()` and `setContentBounds()` take a partial rect in CSS pixels: `setBounds({ x: 100 })` moves without resizing. The size is clamped to the work area. On Windows, the position is clamped into the work area of the monitor the new rect lands on, so the window can move to another monitor but not behind the taskbar. On macOS and Linux, the position is not clamped.

`window.resizeTo()` and `window.resizeBy()` set the outer size, as in a browser. To size the client area, call `setContentBounds({ width, height })`.

## Reactive reads and events

### Reads

Every `appWindow` getter and every `is*()` and `get*()` method is reactive: [`isMaximized()`](../window-api/is-maximized.md), [`isFocused()`](../window-api/is-focused.md), [`getBounds()`](../window-api/get-bounds.md), [`scaleFactor`](../window-api/scale-factor.md), `title`, `theme`, `backdrop`, `chrome` and the rest. Read them in a template or a `computed` and Vue updates the UI when the window changes. In Svelte they are reactive in markup, `$derived` and `$effect`.

The web globals are not reactive. `innerWidth`, `innerHeight`, `screenX` and `devicePixelRatio` are plain numbers; copy them into a `ref`, or a `$state` in Svelte, from a `resize` handler.

> **Note:** [`getBounds()`](../window-api/get-bounds.md) and [`getContentBounds()`](../window-api/get-content-bounds.md) return the last published state. Right after a `setBounds()` or `maximize()` outside an event handler, they can still return the old rect until the next frame. The `is*()` methods re-read the window and are exact.

### Events

The events are spread over four targets. `resize`, `focus` and `blur` fire on both the global `window` and `appWindow`.

| Event                                                                                    | Target                            | Fires when                                                                                | Windows | macOS   | Linux                     |
| ---------------------------------------------------------------------------------------- | --------------------------------- | ----------------------------------------------------------------------------------------- | ------- | ------- | ------------------------- |
| [`resize`](../window-api/event-resize.md)                                                    | `window`, `appWindow`             | the viewport or the scale changes; once at start on `window`                              | yes     | yes     | yes                       |
| [`focus`](../window-api/event-focus.md), [`blur`](../window-api/event-blur.md)                   | `window`, `appWindow`             | the main window gains or loses activation                                                 | yes     | yes     | yes                       |
| [`maximize`](../window-api/event-maximize.md), [`unmaximize`](../window-api/event-unmaximize.md) | `appWindow`                       | the maximized state flips                                                                 | yes     | yes     | yes                       |
| [`minimize`](../window-api/event-minimize.md), [`restore`](../window-api/event-restore.md)       | `appWindow`                       | the window enters or leaves minimized                                                     | yes     | yes     | yes, not on Wayland       |
| [`move`](../window-api/event-move.md)                                                        | `appWindow`                       | the outer position changed, once per frame                                                | yes     | partial | partial                   |
| [`fullscreenchange`](../window-api/event-fullscreenchange.md)                                | `appWindow`                       | fullscreen by any route                                                                   | yes     | yes     | yes                       |
| [`backdropchange`](../window-api/event-backdropchange.md)                                    | `appWindow`                       | `backdrop` or `effectiveBackdrop` changed                                                 | yes     | yes     | yes                       |
| [`visibilitychange`](../window-api/event-visibilitychange.md)                                | `document`                        | minimized or hidden; on Windows also covered, on another desktop or, with the display off | yes     | partial | partial, never on Wayland |
| [`geometrychange`](../window-api/event-geometrychange.md)                                    | `navigator.windowControlsOverlay` | the title bar area moved or resized                                                       | yes     | yes     | yes                       |
| [`close-requested`](../window-api/event-close-requested.md)                                  | `appWindow`                       | the user asks to close                                                                    | yes     | yes     | yes                       |

Every host event is a plain `Event` with no payload. Read the new state from `appWindow` inside the handler; it is already current there.

```vue title="EventLog.vue"
<script setup lang="ts">
import { onMounted, onUnmounted, ref } from "vue";
import { appWindow } from "skathi:app";

const STATE_EVENTS = ["maximize", "unmaximize", "minimize", "restore", "fullscreenchange", "move"];
const log = ref<string[]>([]);
const viewport = ref("");

const push = (e: Event) => (log.value = [e.type, ...log.value].slice(0, 8));
const onResize = (e: Event) => {
  viewport.value = `${Math.round(innerWidth)} x ${Math.round(innerHeight)} @ ${devicePixelRatio}x`;
  push(e);
};

onMounted(() => {
  STATE_EVENTS.forEach((type) => appWindow.addEventListener(type, push));
  addEventListener("resize", onResize);
  addEventListener("focus", push);
  addEventListener("blur", push);
});
onUnmounted(() => {
  STATE_EVENTS.forEach((type) => appWindow.removeEventListener(type, push));
  removeEventListener("resize", onResize);
  removeEventListener("focus", push);
  removeEventListener("blur", push);
});
</script>

<template>
  <div class="panel">
    <p>{{ appWindow.isFocused() ? "Active" : "In the background" }}, {{ viewport }}</p>
    <ol class="log">
      <li v-for="(type, i) in log" :key="i">{{ type }}</li>
    </ol>
  </div>
</template>

<style scoped>
.panel {
  padding: 12px;
  font-size: 13px;
}
.log {
  margin-top: 8px;
  color: #ffffffb0;
}
</style>
```

```svelte title="EventLog.svelte"
<script lang="ts">
  import { appWindow } from "skathi:app";

  const STATE_EVENTS = ["maximize", "unmaximize", "minimize", "restore", "fullscreenchange", "move"];
  let log = $state<string[]>([]);
  let viewport = $state("");

  const push = (e: Event) => (log = [e.type, ...log].slice(0, 8));
  const onResize = (e: Event) => {
    viewport = `${Math.round(innerWidth)} x ${Math.round(innerHeight)} @ ${devicePixelRatio}x`;
    push(e);
  };

  $effect(() => {
    STATE_EVENTS.forEach((type) => appWindow.addEventListener(type, push));
    return () => STATE_EVENTS.forEach((type) => appWindow.removeEventListener(type, push));
  });
</script>

<svelte:window onresize={onResize} onfocus={push} onblur={push} />

<div class="panel">
  <p>{appWindow.isFocused() ? "Active" : "In the background"}, {viewport}</p>
  <ol class="log">
    {#each log as type, i (i)}
      <li>{type}</li>
    {/each}
  </ol>
</div>

<style>
  .panel {
    padding: 12px;
    font-size: 13px;
  }
  .log {
    margin-top: 8px;
    color: #ffffffb0;
  }
</style>
```

### Order within a frame

The host collects changes once per frame and dispatches them in a fixed order: `resize` on `window`, then `visibilitychange`, then `resize` on `appWindow`, `maximize` or `unmaximize`, `minimize` or `restore`, `fullscreenchange`, `backdropchange`, `focus` or `blur` (on `window`, then on `appWindow`), `move`, `geometrychange`, and finally media query `change` events. The CSS environment is updated before the first of them, so `matchMedia()` in a `resize` handler already answers for the new size.

A verb called inside one of these handlers is applied at the next frame, not inside the dispatch.

## Remember the window's bounds

Skathi does not save the window's size, position or maximized state between launches. Store them yourself and apply them at startup.

```ts title="rememberBounds.ts"
import { appWindow } from "skathi:app";

interface Saved {
  x: number;
  y: number;
  width: number;
  height: number;
  maximized: boolean;
}

const KEY = "window-bounds";
const isNum = (n: unknown): n is number => typeof n === "number" && Number.isFinite(n);

function load(): Saved | null {
  try {
    const s: Partial<Record<keyof Saved, unknown>> = JSON.parse(localStorage.getItem(KEY) ?? "null") ?? {};
    const { x, y, width, height } = s;
    if (!isNum(x) || !isNum(y) || !isNum(width) || !isNum(height)) return null;
    return { x, y, width, height, maximized: s.maximized === true };
  } catch {
    return null;
  }
}

export function rememberBounds(): void {
  const saved = load();
  if (saved) {
    appWindow.setBounds({ x: saved.x, y: saved.y, width: saved.width, height: saved.height });
    if (saved.maximized) appWindow.maximize();
  }

  let normal = saved ?? appWindow.getBounds();
  let maximized = saved?.maximized ?? false;
  let timer: ReturnType<typeof setTimeout> | undefined;

  const write = () => localStorage.setItem(KEY, JSON.stringify({ ...normal, maximized }));
  const record = () => {
    if (appWindow.isMinimized() || appWindow.isFullscreen()) return;
    maximized = appWindow.isMaximized();
    if (!maximized) normal = appWindow.getBounds();
    clearTimeout(timer);
    timer = setTimeout(write, 300);
  };

  appWindow.addEventListener("move", record);
  appWindow.addEventListener("maximize", record);
  appWindow.addEventListener("unmaximize", record);
  addEventListener("resize", record);
  addEventListener("pagehide", write);
}
```

Call it before mounting, before `mount(App)` in a Svelte app:

```ts title="main.ts" focus=5
import { createApp } from "@skathi-native/runtime";
import App from "./App.vue";
import { rememberBounds } from "./rememberBounds";

rememberBounds();
createApp(App).mount();
```

The parts that matter:

- **Normal bounds, not current bounds.** A maximized window's rect is the work area, so the code keeps the last normal rect and a separate `maximized` flag. Restoring it puts the window back at its normal size, then maximizes it, so un-maximizing later lands where the user expects.
- **Skip minimized and fullscreen.** On Windows a minimized window reports a position around -32000. Saving that would park the window off screen next time.
- **Write on change, not only at exit.** The writes are debounced, so the state survives a crash too, and `pagehide` saves the last state on every close or quit, a tray `role: "quit"` item included. `localStorage` is flushed to disk when the app quits.
- **Startup timing.** The verbs are queued and applied at the first frame. On Windows that is before the window appears, so it shows at the saved place without jumping.

| Behavior                      | Windows | macOS                   | Linux                         |
| ----------------------------- | ------- | ----------------------- | ----------------------------- |
| Restore the size and position | yes     | yes, on the same screen | yes; only the size on Wayland |
| Restore the maximized state   | yes     | yes                     | yes                           |

> **Warning:** The window opens on the primary display, so the saved position is applied at that display's scale. On Windows, a position saved on a monitor with another scale factor lands off by the ratio of the two scales, then is clamped into the work area of the monitor it falls on. On macOS, positions are relative to the screen the window is on, so a position saved on another screen is applied to the screen the window opened on.

## DPI, coordinates and multiple monitors

Every number in the window API is in CSS pixels: device pixels divided by the window's scale factor. [`appWindow.scaleFactor`](../window-api/scale-factor.md) and [`devicePixelRatio`](../window-api/device-pixel-ratio.md) are the same value. When the window moves to a monitor with another scale, window `resize` fires and media queries on `resolution` are evaluated again.

Several reads describe different rectangles:

| Read                                                                                                                              | What it measures                             | Windows     | macOS and Linux                      |
| --------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- | ----------- | ------------------------------------ |
| [`innerWidth`, `innerHeight`](../window-api/inner-width.md)                                                                           | the box your app paints, without host chrome | yes         | yes                                  |
| [`appWindow.chrome`](../window-api/chrome.md)`.client`                                                                                | the client area                              | yes         | yes                                  |
| [`getContentBounds()`](../window-api/get-content-bounds.md)                                                                           | the client rect with its screen position     | client rect | macOS: the frame, title bar included |
| [`getBounds()`](../window-api/get-bounds.md), [`screenX`, `screenY`](../window-api/screen-x.md), [`outerWidth`](../window-api/outer-width.md) | the outer rect, frame included               | yes         | same as `getContentBounds()`         |
| [`screen`](../window-api/screen.md)                                                                                                   | the display the main window is on            | yes         | yes                                  |

- `innerWidth` is smaller than the client area only while the host draws its fallback title bar strip. Once your app draws its own title bar, the two are equal.
- On Windows, `outerWidth` minus `innerWidth` is the invisible resize border, not a title bar. Read the title bar height from `navigator.windowControlsOverlay.getTitlebarAreaRect()`.
- `screen.availLeft`, `availTop`, `availWidth` and `availHeight` give the work area of the current display, without the taskbar or Dock.

Multi-monitor support is limited today:

- `screen` describes only the display the main window is on. [`window.getScreenDetails()`](../window-api/get-screen-details.md) lists every display, with its position, work area, scale and name, in the coordinates of `getBounds()`.
- On Windows, `setBounds()` can move the window to another monitor; the position is then clamped into that monitor's work area.
- On Windows with monitors at different scales, `getBounds()` divides every coordinate by the window's current scale, so a position on another monitor is not in that monitor's CSS pixels.
- A pop-out can cover a chosen monitor with `<SkWindow cover="monitor" :monitor="1">`, on Windows only. The [pop-out guide](pop-out-windows.md) shows it.

## Theme and backdrop

<Demo
  id="windows/theme-backdrop"
  caption="Theme light, dark and system, and backdrop mica, acrylic and none, switched live."
/>

```vue title="ThemeBackdrop.vue"
<script setup lang="ts">
import { appWindow } from "skathi:app";

const THEMES = ["system", "light", "dark"];
const BACKDROPS = ["mica", "acrylic", "none"];

appWindow.theme = localStorage.getItem("theme") ?? "system";

function setTheme(theme: string) {
  appWindow.theme = theme;
  localStorage.setItem("theme", theme);
}
</script>

<template>
  <div class="panel">
    <div class="row">
      <button v-for="t in THEMES" :key="t" class="chip" :class="{ on: appWindow.theme === t }" @click="setTheme(t)">
        {{ t }}
      </button>
    </div>
    <div class="row">
      <button
        v-for="b in BACKDROPS"
        :key="b"
        class="chip"
        :class="{ on: appWindow.backdrop === b }"
        @click="appWindow.backdrop = b"
      >
        {{ b }}
      </button>
    </div>
    <p>Drawn: {{ appWindow.effectiveBackdrop }}</p>
  </div>
</template>

<style scoped>
.panel {
  --fg: #1b1b1b;
  --chip: #0000000f;
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 16px;
  color: var(--fg);
}
@media (prefers-color-scheme: dark) {
  .panel {
    --fg: #f3f3f3;
    --chip: #ffffff14;
  }
}
.row {
  display: flex;
  gap: 6px;
}
.chip {
  padding: 6px 12px;
  border-radius: 6px;
  background: var(--chip);
  color: var(--fg);
}
.chip.on {
  background: #0067c0;
  color: #ffffff;
}
</style>
```

```svelte title="ThemeBackdrop.svelte"
<script lang="ts">
  import { appWindow } from "skathi:app";

  const THEMES = ["system", "light", "dark"];
  const BACKDROPS = ["mica", "acrylic", "none"];

  appWindow.theme = localStorage.getItem("theme") ?? "system";

  function setTheme(theme: string) {
    appWindow.theme = theme;
    localStorage.setItem("theme", theme);
  }
</script>

<div class="panel">
  <div class="row">
    {#each THEMES as t (t)}
      <button class="chip" class:on={appWindow.theme === t} onclick={() => setTheme(t)}>{t}</button>
    {/each}
  </div>
  <div class="row">
    {#each BACKDROPS as b (b)}
      <button class="chip" class:on={appWindow.backdrop === b} onclick={() => (appWindow.backdrop = b)}>{b}</button>
    {/each}
  </div>
  <p>Drawn: {appWindow.effectiveBackdrop}</p>
</div>

<style>
  .panel {
    --fg: #1b1b1b;
    --chip: #0000000f;
    display: flex;
    flex-direction: column;
    gap: 12px;
    padding: 16px;
    color: var(--fg);
  }
  @media (prefers-color-scheme: dark) {
    .panel {
      --fg: #f3f3f3;
      --chip: #ffffff14;
    }
  }
  .row {
    display: flex;
    gap: 6px;
  }
  .chip {
    padding: 6px 12px;
    border-radius: 6px;
    background: var(--chip);
    color: var(--fg);
  }
  .chip.on {
    background: #0067c0;
    color: #ffffff;
  }
</style>
```

### Theme

[`appWindow.theme`](../window-api/theme.md) is `"system"`, `"light"` or `"dark"`, like Electron's `nativeTheme.themeSource`. It drives `@media (prefers-color-scheme)` for the whole app, so the stylesheet above follows it with no extra code.

- It starts at `"system"` on every launch, or at `window.theme` from `sk.config.json`, which is in place before the window is first shown. It is not saved, which is why the sample stores the choice itself.
- Names are case-sensitive: `"Dark"` prints an advisory and is ignored.
- There is no theme event. To react in script, listen for `change` on `matchMedia("(prefers-color-scheme: dark)")`.

| Effect of `appWindow.theme`                    | Windows                                  | macOS                                    | Linux                  |
| ---------------------------------------------- | ---------------------------------------- | ---------------------------------------- | ---------------------- |
| `prefers-color-scheme` in CSS and `matchMedia` | yes                                      | yes                                      | yes                    |
| Native caption colours and backdrop tint       | yes, for every window, pop-outs included | yes, for every window, pop-outs included | no: they follow the OS |

On macOS the theme also reaches what AppKit opens for the app: the file dialogs, alerts, menus and the color panel. The traffic lights follow it too, so over a dark title bar on a Mac in light mode, set `"dark"` and the lights of an inactive window stay readable.

### Backdrop

[`appWindow.backdrop`](../window-api/backdrop.md) picks the material behind your app: `"mica"` (the default), `"mica-alt"`, `"acrylic"`, `"transparent"` or `"none"`. The setter also accepts `"tabbed"`, `"blur"` and `"opaque"` as aliases. The material shows only where your app does not paint an opaque background, so keep the root and large panels translucent.

The getter returns the material actually applied. Set `"blur"` and it reads `"acrylic"`; on Windows builds before 22621, `"mica"` and `"mica-alt"` read back `"acrylic"`. [`effectiveBackdrop`](../window-api/effective-backdrop.md) tells you what is drawn right now, and [`backdropchange`](../window-api/event-backdropchange.md) fires when either value changes.

| Material                      | Windows 11 | macOS                                       | Linux                                         |
| ----------------------------- | ---------- | ------------------------------------------- | --------------------------------------------- |
| `mica`, `mica-alt`, `acrylic` | as named   | one behind-window blur for all three        | drawn opaque; `effectiveBackdrop` is `"none"` |
| `transparent`                 | yes        | yes                                         | depends on the compositor                     |
| `none`                        | yes        | yes                                         | yes                                           |
| In fullscreen                 | kept       | drawn flat; `effectiveBackdrop` is `"none"` | as above                                      |

> **Note:** Pop-out windows do not follow `appWindow.backdrop`. Each one takes the backdrop from its own `backdrop` prop, or else from the `backdrop` in `sk.config.json`.

## Taskbar and dock

| Feature                         | API                                                                                                              | Windows                    | macOS                  | Linux                                                               |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------- | -------------------------- | ---------------------- | ------------------------------------------------------------------- |
| Name in the taskbar and Alt-Tab | [`appWindow.title`](../window-api/title.md)                                                                          | yes                        | yes                    | yes                                                                 |
| Icon                            | [`windows.icon`](../window-api/config-windows-icon.md), [`macos.icon`](../window-api/config-macos-icon.md) at build time | yes                        | yes                    | from the `.desktop` entry matched by [`id`](../window-api/config-id.md) |
| Badge                           | [`navigator.setAppBadge()`](../window-api/set-app-badge.md)                                                          | a red overlay icon         | the Dock badge         | not available                                                       |
| Progress                        | [`appWindow.setProgressBar()`](../window-api/set-progress-bar.md)                                                    | the taskbar button fills   | a bar on the Dock icon | KDE Plasma, Dash to Dock and Plank                                  |
| Ask for attention               | [`window.focus()`](../window-api/window-focus.md)                                                                    | flashes the taskbar button | bounces the Dock icon  | No attention request                                                |
| Tray icon                       | [`appTray`](../window-api/app-tray.md)                                                                               | yes                        | menu bar               | not available                                                       |
| Remove the taskbar button       | [`hide()`](../window-api/hide.md)                                                                                    | yes                        | hides the window       | yes; minimizes instead on Wayland                                   |

`navigator.setAppBadge(n)` shows a number, `99+` above 99, or a dot with no argument; `0` or [`navigator.clearAppBadge()`](../window-api/clear-app-badge.md) clears it. The runtime's typings declare both. They do not exist on Linux, so check before calling:

```ts
export async function showUnread(count: number): Promise<void> {
  if ("setAppBadge" in navigator) await navigator.setAppBadge(count);
}
```

By default `window.focus()` does not steal focus: it asks for attention instead. Set `"focus": "raise"` in the `window` block to make it bring the window to the front. `appWindow.show()` always raises.

[`appWindow.setProgressBar({ progress })`](../window-api/set-progress-bar.md) fills the taskbar button on Windows and draws a bar across the Dock icon on macOS; on Linux, KDE Plasma, Dash to Dock and Plank draw it on the app's icon. `status: "none"` removes it.

> **Note:** There is no way to change the icon at runtime yet.

## Pitfalls

- **Listening on the wrong target.** `maximize`, `minimize`, `move` and the other state events go to `appWindow` only, and `visibilitychange` to `document`. `resize`, `focus` and `blur` go to both `window` and `appWindow`.
- **Trusting a getter under Wayland.** There, `isMinimized()` is always `false` and `isVisible()` always `true`, because the compositor reports neither state.
- **Reading geometry right after a verb.** `getBounds()` can lag one frame behind `setBounds()`. Read the new rect in the `move` or `resize` handler instead.
- **Expecting a fixed window size from `innerWidth`.** It changes with host chrome and DPI; react to `resize` or use CSS media queries.
- **Unit tests.** Outside the host, `appWindow` is an inert stand-in: `is*()` methods return `false`, every other member is a no-op, and each access warns once.

## More window guides

- [Custom title bar](custom-title-bar.md): draw your own title bar, drag regions and caption buttons, and the Windows 11 snap layouts.
- [Pop-out windows](pop-out-windows.md): open more OS windows with `<SkWindow>` that share your app's state.
- [Closing, hiding and quitting](closing-and-background.md): ask before closing, keep running in the background, and save data on quit.

## A mini player

Set the minimum and aspect ratio on the native content area, in CSS pixels. Passing `null` to either setter clears the constraint. A new minimum that exceeds the current size grows the window. `setMaxSize()` applies the upper bound.

```ts
appWindow.setMinSize({ width: 240, height: 135 });
appWindow.setAspectRatio(16 / 9);
appWindow.pinchResize = {};
appWindow.alwaysOnTop = true;
appWindow.visibleOnAllWorkspaces = true;
appWindow.setBounds({ width: 420 }, { animate: { duration: 180, easing: "ease-out" } });
```

[`pinchResize`](../window-api/pinch-resize.md) scales the player about its centre from the frame where the pinch began. Cancel `gesturestart` when `event.altKey` is set to reserve Alt or Option plus pinch for [zooming the picture](pen-input.md#trackpad-zoom). Assign `null` to leave every pinch to the page.

On macOS both pinning properties together move the existing content into a nonactivating panel above other apps’ fullscreen Spaces. Clicking a field can give it keyboard focus while the other app keeps its menu bar. Clearing either property returns the content to its original window. Windows keeps the player above ordinary borderless fullscreen windows on its current desktop. Exclusive display modes, secure desktops and other topmost windows have their own ordering. Wayland assigns stacking and workspace membership itself.

For a player that hides its controls when idle, use the caption-button rectangle before hiding the cursor. This example assumes a custom title bar extending across the viewport.

```ts
function hideControlsAt(x: number, y: number) {
  const r = appWindow.getWindowButtonsRect();
  if (r && x >= r.x && x < r.x + r.width && y >= r.y && y < r.y + r.height) return;
  appWindow.setWindowButtonsVisible(false, { fade: 150 });
}
```

Pass `PointerEvent.clientX` and `clientY` to this function. Call `setWindowButtonsVisible(true)` when the controls return. On Windows and Linux these methods address the Skathi caption overlay. On macOS they address the traffic lights and their current AppKit layout. [Caption button geometry](../window-api/get-window-buttons-rect.md)

Use `appWindow.setFullscreen(true, { transition: "fade" })` to cover the content in black before macOS takes its fullscreen snapshot. Skathi reveals the content after AppKit completes or cancels the transition. The same option applies on exit. The existing `fullscreenwillchange`, `fullscreenchange` and `fullscreencancel` events report progress. Windows, Linux and reduced motion use the system transition. [Fullscreen options](../window-api/set-fullscreen.md)

Use `hide({ fade: 150 })` and `show({ fade: 150 })` to fade to or from the window’s configured opacity. An animated bounds change lays out the content on each frame. Observe `move` and `resize` for intermediate and final bounds.

## See also

- [Window API reference](../window-api.md)
- [`appWindow`](../window-api/app-window.md), [`defineWindow()`](../window-api/define-window.md), [`window` in sk.config.json](../window-api/config-window.md)
- [`setBounds()`](../window-api/set-bounds.md), [`getBounds()`](../window-api/get-bounds.md), [`setFullscreen()`](../window-api/set-fullscreen.md), [`alwaysOnTop`](../window-api/always-on-top.md)
- [`theme`](../window-api/theme.md), [`backdrop`](../window-api/backdrop.md), [`effectiveBackdrop`](../window-api/effective-backdrop.md)
- [`prefers-color-scheme`](../css/media-prefers-color-scheme.md), [`display-mode`](../css/media-display-mode.md)
- [`matchMedia()`](../web-platform/match-media.md), [Fullscreen API](../web-platform/fullscreen-api.md), [`localStorage`](../web-platform/local-storage.md), [`navigator.setAppBadge()`](../web-platform/navigator-set-app-badge.md)
