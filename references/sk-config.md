# sk.config.json

> Every key of an app's sk.config.json, with its type, default, allowed values, platform notes and an example.

Source: https://skathi.land/sk-config/

`sk.config.json` sits in the app's root, next to `package.json`. `sk dev`, `sk build`, `sk publish` and
`sk check` read it; the host reads the `window` block and the launch keys before the main window opens.
Every key is optional.

```json
{
  "$schema": "./node_modules/@skathi-native/runtime/sk.config.schema.json",
  "name": "notes",
  "productName": "Notes",
  "version": "1.0.0",
  "window": { "title": "Notes", "width": 960, "height": 640 },
  "windows": { "icon": "assets/icon.png" }
}
```

An unknown top-level key is a warning, since other tools may share the file. An unknown key under
`windows`, `macos`, `check` or a pack is an error, so a typo cannot ship silently. Inside `window`, an unknown
key is ignored. Keys that start with `$` are allowed everywhere.

This page is generated from the JSON schema in `@skathi-native/runtime` (`sk.config.schema.json`), the same
file editors use to complete and check the config.

## Editor support

`sk create` writes the `$schema` line, so editors complete and check every key below.

### `$schema`

The JSON Schema this file is checked against in the editor; ignored by sk.

- Type: `string`

```json
{
  "$schema": "./node_modules/@skathi-native/runtime/sk.config.schema.json"
}
```

## Identity

Who the app is: the name its data is stored under, the name people see, its version and its launch identity.

### `name`

The app's identity: names its storage directory (%LOCALAPPDATA%\<name>\storage on Windows) and its devtools slot. Default: the app directory's name.

- Type: `string`
- Default: the app directory's name
- Constraints: Not empty
- Platforms: The storage directory is `%LOCALAPPDATA%\<name>\storage` on Windows, `~/Library/Application Support/<name>/storage` on macOS and `$XDG_DATA_HOME/<name>/storage` (`~/.local/share`) on Linux.
- Renaming the exe does not move the app's data: the packaged app keeps the `name` it was built with.
- `SK_APP_NAME` in the environment overrides it, so two dev instances can keep separate storage.

```json
{
  "name": "notes"
}
```

### `productName`

The display name, stamped into the exe and the bundle. Default: window.title, else name.

- Type: `string`
- Default: `window.title`, else `name`
- Constraints: Not empty
- It is the default of `windows.exeName` and `macos.exeName`.

```json
{
  "productName": "Notes"
}
```

### `version`

The app's version: semver ("1.2.3", "1.2.3-beta.1"), up to four numeric parts of at most 65535. Default: package.json "version", else 0.0.0 with a warning.

- Type: `string`
- Default: `package.json` `"version"`, else `0.0.0` with a warning
- Constraints: Matches `/^\s*v?\d+(\.\d+){0,3}([-+].*)?\s*$/`
- A leading `v` is accepted. The numeric parts become the exe's file version; a missing part is 0.

```json
{
  "version": "1.4.0"
}
```

### `id`

The launch identity, reverse-DNS style ("gl.argon.notes"): names the single-instance lock and the URL scheme registration. Default: name.

- Type: `string`
- Default: `name`
- Constraints: Matches `/^\s*[A-Za-z0-9][A-Za-z0-9._-]{0,127}\s*$/`
- Platforms: Windows: partial, macOS: partial, Linux: supported
- It is also the default `macos.bundleId`, with `"_"` written as `"-"`.
- On Windows and macOS, it is only the launch identity; the window does not carry it.
- Details: [id in the Window API](window-api/config-id.md)

```json
{
  "id": "com.example.notes"
}
```

## Main window

Read by the host once, before the main window opens; a change needs a restart. Each key also has a page in the [Window API](window-api.md#startup-configuration) with its run-time counterpart.

### `window`

The main window, as the host opens it.

- Type: `object`
- A key the host does not know is ignored without a warning, and a value of the wrong type keeps the default.
- `SK_WINDOW=1280x800` in the environment overrides `width` and `height`.
- Details: [window in the Window API](window-api/config-window.md)

```json
{
  "window": {
    "title": "Notes",
    "width": 960,
    "height": 640,
    "minWidth": 480,
    "minHeight": 320,
    "backdrop": "mica"
  }
}
```

#### `window.title`

The window title.

- Type: `string`
- Default: `"Skathi"`
- Details: [window.title in the Window API](window-api/config-window-title.md)

```json
{
  "window": { "title": "Notes" }
}
```

#### `window.width`

Initial width in logical pixels.

- Type: `number`
- Default: `640`
- Constraints: > 0
- Details: [window.width in the Window API](window-api/config-window-width.md)

```json
{
  "window": { "width": 1280 }
}
```

#### `window.height`

Initial height in logical pixels.

- Type: `number`
- Default: `420`
- Constraints: > 0
- Details: [window.height in the Window API](window-api/config-window-height.md)

```json
{
  "window": { "height": 800 }
}
```

#### `window.minWidth`

Minimum width in logical pixels. Above 500, Windows 11 snap layouts reject the window.

- Type: `number`
- Constraints: >= 0
- Details: [window.minWidth in the Window API](window-api/config-window-min-width.md)

```json
{
  "window": { "minWidth": 480 }
}
```

#### `window.minHeight`

Minimum height in logical pixels.

- Type: `number`
- Constraints: >= 0
- Details: [window.minHeight in the Window API](window-api/config-window-min-height.md)

```json
{
  "window": { "minHeight": 320 }
}
```

#### `window.x`

Where the window opens: logical pixels from the left of the monitor's work area. Without it the window is centred horizontally. Kept inside the work area.

- Type: `number`
- Default: centred
- Platforms: Windows: supported, macOS: supported, Linux: partial
- On Linux under Wayland, the compositor places the window and `x` is ignored.
- Details: [window.x in the Window API](window-api/config-window-x.md)

```json
{
  "window": { "x": 24 }
}
```

#### `window.y`

Where the window opens: logical pixels from the top of the monitor's work area. Without it the window is centred vertically. Kept inside the work area.

- Type: `number`
- Default: centred
- Platforms: Windows: supported, macOS: supported, Linux: partial
- On Linux under Wayland, the compositor places the window and `y` is ignored.
- Details: [window.y in the Window API](window-api/config-window-y.md)

```json
{
  "window": { "y": 24 }
}
```

#### `window.center`

true: the window opens centred on its monitor's work area, which is also what happens without x and y. With x or y it wins, with a warning.

- Type: `boolean`
- Default: `false`
- Platforms: Windows: supported, macOS: supported, Linux: partial
- On Linux under Wayland, the compositor places the window.
- Details: [window.center in the Window API](window-api/config-window-center.md)

```json
{
  "window": { "center": true }
}
```

#### `window.monitor`

The monitor the window opens on: "primary" (default), "cursor" (the one under the mouse pointer; Windows only, elsewhere the primary) or an index from 0. A missing index opens on the primary monitor with an advisory.

- Type: `"primary" | "cursor" | integer`
- Default: `"primary"`
- Constraints: >= 0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- On macOS and Linux, `"cursor"` opens on the primary monitor with an advisory.
- On Linux under Wayland, the compositor picks the monitor.
- Details: [window.monitor in the Window API](window-api/config-window-monitor.md)

```json
{
  "window": { "monitor": "cursor" }
}
```

#### `window.frame`

false only prints an advisory: the window keeps its frame, shadow, animations and edge resizing. Hide the OS title bar with titleBarStyle "hidden".

- Type: `boolean`
- Details: [window.frame in the Window API](window-api/config-window-frame.md)

```json
{
  "window": { "frame": false }
}
```

#### `window.titleBarStyle`

"default": the OS draws the title bar. "hidden": the app draws it (default). "hiddenInset": treated as "hidden" on every OS, with an advisory.

- Type: `"default" | "hidden" | "hiddenInset"`
- Default: `"hidden"`
- Allowed values:
  - `"default"`: The OS draws the title bar and its buttons.
  - `"hidden"`: The default. The app draws the title bar. On macOS the traffic lights stay at its left.
  - `"hiddenInset"`: Treated as `"hidden"` on every OS, macOS included, with an advisory.
- Details: [window.titleBarStyle in the Window API](window-api/config-window-title-bar-style.md)

```json
{
  "window": { "titleBarStyle": "default" }
}
```

#### `window.titleBarHeight`

Height of the app-drawn title bar strip, in logical pixels.

- Type: `number`
- Default: `32`
- Constraints: >= 0
- Platforms: Windows: supported, macOS: partial, Linux: supported
- On macOS, automatic traffic light placement follows height changes. An explicit position takes precedence.
- Details: [window.titleBarHeight in the Window API](window-api/config-window-title-bar-height.md)

```json
{
  "window": { "titleBarHeight": 44 }
}
```

#### `window.titleBarFallback`

Draw a host title bar strip until the app paints its first app-region: drag area. Default true; ignored with titleBarStyle "default".

- Type: `boolean`
- Default: `true`
- Details: [window.titleBarFallback in the Window API](window-api/config-window-title-bar-fallback.md)

```json
{
  "window": { "titleBarFallback": false }
}
```

#### `window.titleBarOverlay`

The caption buttons drawn over the app's own title bar: true, false, or their height and colors.

- Type: `boolean | object`
- Default: `false`
- Constraints: An object with unknown keys is an error
- Platforms: Windows: supported, macOS: not planned, Linux: supported
- On macOS the height repositions the native traffic lights. Custom button colours and host-drawn controls are unavailable.
- Details: [window.titleBarOverlay in the Window API](window-api/config-window-title-bar-overlay.md)

```json
{
  "window": {
    "titleBarOverlay": { "height": 40, "color": "#00000000", "symbolColor": "#1f1f1f" }
  }
}
```

##### `window.titleBarOverlay.height`

Overlay height; sets titleBarHeight.

- Type: `number`
- Default: `titleBarHeight`, `32`
- Constraints: >= 0
- Platforms: Windows: supported, macOS: not planned, Linux: supported
- On macOS the height repositions the native traffic lights. Custom button colours and host-drawn controls are unavailable.
- Details: [window.titleBarOverlay.height in the Window API](window-api/config-window-title-bar-overlay-height.md)

```json
{
  "window": { "titleBarOverlay": { "height": 40 } }
}
```

##### `window.titleBarOverlay.color`

Background color of the caption buttons (a CSS color).

- Type: `string`
- Default: transparent
- Platforms: Windows: supported, macOS: not planned, Linux: supported
- On macOS the height repositions the native traffic lights. Custom button colours and host-drawn controls are unavailable.
- Details: [window.titleBarOverlay.color in the Window API](window-api/config-window-title-bar-overlay-color.md)

```json
{
  "window": { "titleBarOverlay": { "color": "#00000000" } }
}
```

##### `window.titleBarOverlay.symbolColor`

Glyph color of the caption buttons (a CSS color).

- Type: `string`
- Default: `#000000e0` in the light theme, `#ffffffe0` in the dark one
- Platforms: Windows: supported, macOS: not planned, Linux: supported
- On macOS the height repositions the native traffic lights. Custom button colours and host-drawn controls are unavailable.
- Details: [window.titleBarOverlay.symbolColor in the Window API](window-api/config-window-title-bar-overlay-symbol-color.md)

```json
{
  "window": { "titleBarOverlay": { "symbolColor": "#1f1f1f" } }
}
```

#### `window.backdrop`

The window material behind transparent content. blur is acrylic; tabbed is mica-alt; opaque is none.

- Type: `"mica" | "mica-alt" | "tabbed" | "acrylic" | "blur" | "transparent" | "none" | "opaque"`
- Default: `"mica"`
- Platforms: Windows: supported, macOS: partial, Linux: partial
- Allowed values:
  - `"mica"`: The default.
  - `"mica-alt"`: `tabbed` is a synonym.
  - `"tabbed"`: A synonym of `"mica-alt"`.
  - `"acrylic"`: `blur` is a synonym.
  - `"blur"`: A synonym of `"acrylic"`, with an advisory.
  - `"transparent"`: On Linux it depends on the compositor.
  - `"none"`: `opaque` is a synonym.
  - `"opaque"`: A synonym of `"none"`.
- On macOS, the three materials draw the same behind-window blur.
- On Linux, the three materials draw an opaque fill.
- Details: [window.backdrop in the Window API](window-api/config-window-backdrop.md)

```json
{
  "window": { "backdrop": "acrylic" }
}
```

#### `window.corner`

The window's corners on Windows 11, as appWindow.corner: "system" (default), "none", "small" and "round" are the corners the system draws, a number is a radius in CSS px. A radius needs a backdrop of "transparent" or "none" and no system title bar.

- Type: `unknown`
- Default: `"system"`
- Platforms: Windows: partial, macOS: not planned, Linux: not planned
- New in 0.15: Arrived in 0.15.0.
- Windows 11 only. A radius needs a `backdrop` of `transparent` or `none` and a hidden title bar.
- Windows 10, macOS and Linux keep the system's corners.
- A radius needs a `backdrop` of `transparent` or `none` and a hidden title bar.
- Details: [window.corner in the Window API](window-api/config-window-corner.md)

```json
{
  "window": { "corner": 20 }
}
```

#### `window.theme`

The color scheme the app starts with, as appWindow.theme: "system" (default) follows the OS, "light" and "dark" force one. Set before the window is first shown.

- Type: `"system" | "light" | "dark"`
- Default: `"system"`
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Allowed values:
  - `"system"`: Follows the OS setting.
  - `"light"`: Forces light. On Linux, only `prefers-color-scheme` follows.
  - `"dark"`: Forces dark. On Linux, only `prefers-color-scheme` follows.
- On Linux, only `prefers-color-scheme` follows; nothing the OS draws changes.
- Details: [window.theme in the Window API](window-api/config-window-theme.md)

```json
{
  "window": { "theme": "system" }
}
```

#### `window.resizable`

Whether the user can resize the window.

- Type: `boolean`
- Default: `true`
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.2.0, Linux: supported since 0.3.0
- Details: [window.resizable in the Window API](window-api/config-window-resizable.md)

```json
{
  "window": { "resizable": false }
}
```

#### `window.minimizable`

Whether the window has a minimize button.

- Type: `boolean`
- Default: `true`
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.2.0, Linux: supported since 0.3.0
- Details: [window.minimizable in the Window API](window-api/config-window-minimizable.md)

```json
{
  "window": { "minimizable": false }
}
```

#### `window.maximizable`

Whether the window can be maximized.

- Type: `boolean`
- Default: `true`
- Details: [window.maximizable in the Window API](window-api/config-window-maximizable.md)

```json
{
  "window": { "maximizable": false }
}
```

#### `window.alwaysOnTop`

Keep the window above other windows.

- Type: `boolean`
- Default: `false`
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- On Linux under Wayland, it prints an advisory and does nothing.
- Details: [window.alwaysOnTop in the Window API](window-api/config-window-always-on-top.md)

```json
{
  "window": { "alwaysOnTop": true }
}
```

#### `window.hdrOutput`

Draw the window into an HDR target on a display in HDR mode, whatever the page shows. A window with a half-float <sk-surface> switches by itself.

- Type: `boolean`
- Default: `false`
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- On Linux the window stays 8-bit.
- Details: [window.hdrOutput in the Window API](window-api/config-window-hdr-output.md)

```json
{
  "window": { "hdrOutput": true }
}
```

#### `window.focus`

"raise": window.focus() brings the window to the front and takes the keyboard. Without it, focus() only requests attention (a taskbar flash or Dock bounce). It does not change how the window opens.

- Type: `"raise"`
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Allowed values:
  - `"raise"`
- On Linux under Wayland, the compositor may refuse to raise the window.
- Details: [window.focus in the Window API](window-api/config-window-focus.md)

```json
{
  "window": { "focus": "raise" }
}
```

#### `window.devtools`

Overrides the top-level "devtools" for this window.

- Type: `boolean`
- Default: the top-level `devtools`, else `true`
- Details: [window.devtools in the Window API](window-api/config-window-devtools.md)

```json
{
  "window": { "devtools": false }
}
```

#### `window.httpCache`

The disk HTTP cache: { "maxMB": N } caps it (0 turns it off); false turns it off. Default 256 MB.

- Type: `false | object`
- Default: the top-level `httpCache`
- Constraints: An object requires `maxMB`

```json
{
  "window": { "httpCache": { "maxMB": 64 } }
}
```

##### `window.httpCache.maxMB`

The cap in megabytes; 0 = no cache.

- Type: `number` (required)
- Constraints: >= 0

```json
{
  "window": { "httpCache": { "maxMB": 64 } }
}
```

#### `window.colorPicker`

What <input type="color"> opens. "builtin": Skathi's picker, drawn in the window under the input. "system": the OS color dialog (ChooseColor on Windows, NSColorPanel on macOS, zenity or kdialog on Linux).

- Type: `"builtin" | "system"`
- Default: the top-level `colorPicker`
- Allowed values:
  - `"builtin"`
  - `"system"`

```json
{
  "window": { "colorPicker": "system" }
}
```

#### `window.input`

How input moves the app's own content.

- Type: `object`
- Default: the top-level `input`
- Constraints: Unknown keys are errors

```json
{
  "window": { "input": { "wheelScrollScale": 1.5 } }
}
```

##### `window.input.smoothWheel`

Animate mouse-wheel steps unless the system requests reduced motion. Touchpad input stays immediate.

- Type: `boolean`
- Default: `true`

```json
{
  "window": { "input": { "smoothWheel": false } }
}
```

##### `window.input.wheelScrollScale`

How far a mouse-wheel notch scrolls scroll containers, text areas and the editor, as a multiple of a browser's distance; kept between 0.1 and 10. WheelEvent deltas and touchpad scrolling are not scaled. Default 1.

- Type: `number`
- Constraints: > 0

```json
{
  "window": { "input": { "wheelScrollScale": 1.5 } }
}
```

#### `window.effects`

The app's own --shading effects.

- Type: `object`
- Default: the top-level `effects`
- Constraints: Unknown keys are errors

```json
{
  "window": { "effects": { "prewarm": true } }
}
```

##### `window.effects.prewarm`

Create app effect pipelines on a background thread when the window opens. Use true for all effects or a list of names as used in --shading. The default is false, which creates each pipeline on first use.

- Type: `boolean | string[]`
- Constraints: Each item: not empty

```json
{
  "window": { "effects": { "prewarm": true } }
}
```

##### `window.effects.cache`

Deprecated. The CLI packages compiled shaders with the app. Remove this setting.

- Type: `boolean`

```json
{
  "window": { "effects": { "cache": true } }
}
```

## Runtime

Settings the host reads at start. Each also works inside `window`, where it wins over the top-level key.

### `devtools`

false turns the devtools listener and F12 off at start in a host that carries them; the app can turn them on later.

- Type: `boolean`
- Default: `true`
- `false` starts no devtools listener, writes no handshake file and declines F12; `appDevtools.enable()` starts them later.
- `SK_DEVTOOLS=1` in the environment forces them on and locks them; `SK_DEVTOOLS=0` only changes the start state.
- A published app has devtools only with `publishDevtools`.

```json
{
  "devtools": false
}
```

### `httpCache`

The disk HTTP cache: { "maxMB": N } caps it (0 turns it off); false turns it off. Default 256 MB.

- Type: `false | object`
- Default: `{ "maxMB": 256 }`
- Constraints: An object requires `maxMB`
- `SK_HTTP_CACHE` in the environment wins: `0` or `off` turns the cache off, a number is the cap in MB.

```json
{
  "httpCache": { "maxMB": 64 }
}
```

#### `httpCache.maxMB`

The cap in megabytes; 0 = no cache.

- Type: `number` (required)
- Constraints: >= 0

```json
{
  "httpCache": { "maxMB": 64 }
}
```

### `colorPicker`

What <input type="color"> opens. "builtin": Skathi's picker, drawn in the window under the input. "system": the OS color dialog (ChooseColor on Windows, NSColorPanel on macOS, zenity or kdialog on Linux).

- Type: `"builtin" | "system"`
- Default: `"builtin"`
- Allowed values:
  - `"builtin"`
  - `"system"`
- An app can also show its own picker per input by cancelling the input's `showpicker` event ([Form controls](elements/form-controls.md#show-your-own-picker)).
- With `"system"` the input's `alpha`, `colorspace` and `hdr` do not reach the OS dialog; its sRGB pick is converted to the input's space.

```json
{
  "colorPicker": "system"
}
```

### `input`

How input moves the app's own content.

- Type: `object`
- Default: `{ "wheelScrollScale": 1 }`
- Constraints: Unknown keys are errors

```json
{
  "input": { "wheelScrollScale": 1.5 }
}
```

#### `input.smoothWheel`

Animate mouse-wheel steps unless the system requests reduced motion. Touchpad input stays immediate.

- Type: `boolean`
- Default: `true`

```json
{
  "input": { "smoothWheel": false }
}
```

#### `input.wheelScrollScale`

How far a mouse-wheel notch scrolls scroll containers, text areas and the editor, as a multiple of a browser's distance; kept between 0.1 and 10. WheelEvent deltas and touchpad scrolling are not scaled. Default 1.

- Type: `number`
- Default: `1`
- Constraints: > 0
- At 1 a notch scrolls what it does in a browser: 100 px at Windows' default of 3 lines to scroll, 40 px per line on macOS, 120 px on Linux.
- It scales scroll containers, `<textarea>` and `<sk-editor>`. `WheelEvent.deltaX` and `deltaY` stay a browser's, and touchpad scrolling, already in pixels, is not scaled.
- [`app.wheelScrollScale`](std/app-wheel-scroll-scale.md) reads and changes it at run time.

```json
{
  "input": { "wheelScrollScale": 1.5 }
}
```

### `effects`

The app's own --shading effects.

- Type: `object`
- Default: `{ "prewarm": false }`
- Constraints: Unknown keys are errors

```json
{
  "effects": { "prewarm": ["glass"] }
}
```

#### `effects.prewarm`

Create app effect pipelines on a background thread when the window opens. Use true for all effects or a list of names as used in --shading. The default is false, which creates each pipeline on first use.

- Type: `boolean | string[]`
- Default: `false`
- Constraints: Each item: not empty
- `sk build` packages the compiled effects with the app. With `false`, the renderer creates an effect’s pipelines in the first frame that draws it. Pipeline creation can delay that frame.
- `true` creates the pipelines for every app effect on a background thread when the window opens and again after `sk dev` reloads the effects, so the first frame that draws one finds it ready. On macOS and Linux it also builds the backdrop pipelines and the built-in effects (`frost`, `glow`, `noise`) ahead; on Windows those are always built ahead. A frame that needs an effect still being built waits for that one.
- A list builds only the effects it names, as `--shading` names them: the right choice for an app with many effects of which few are on screen early, or with a start-up CPU or memory budget. An empty list is `false`. A name that is not one of the app's effects is reported by `sk build` and ignored.

```json
{
  "effects": { "prewarm": ["glass", "ripples"] }
}
```

#### `effects.cache`

Deprecated. The CLI packages compiled shaders with the app. Remove this setting.

- Type: `boolean`
- Deprecated. The CLI accepts this setting for older apps and ignores it. You can remove it. The renderer reads app shaders from the payload and no longer writes a separate bytecode cache.

```json
{
  "effects": { "cache": true }
}
```

## Text

How the host draws text, for the whole app. Read once at start; a change needs a restart.

### `textRendering`

Which rasterizer draws text. "skathi-mode": glyphs from the font's unhinted outlines, grayscale, emboldened a little for light text on dark, as macOS draws them; font-smoothing: antialiased turns the emboldening off and subpixel-antialiased is ignored. "optimized": the platform's own rasterizer (DirectWrite with ClearType on Windows, CoreText on macOS, swash on Linux), where font-smoothing and font-dilation apply. The default is skathi-mode on Windows and Linux and optimized on macOS, where skathi-mode draws the same. The SK_TEXT_RENDERING environment variable, set to skathi-mode or optimized, decides over this.

- Type: `"skathi-mode" | "optimized"`
- Default: `"skathi-mode"` on Windows and Linux, `"optimized"` on macOS
- Platforms: macOS: `"skathi-mode"` draws the same as `"optimized"`, with CoreText. Linux: `"optimized"` is swash's own rasterizer.
- Allowed values:
  - `"skathi-mode"`: Text looks as it does on a Mac at every size and scale. `font-smoothing: antialiased` turns the emboldening off; `subpixel-antialiased` and `font-dilation` change nothing.
  - `"optimized"`: ClearType and the font's hinting on Windows: sharper stems at 100 % scale, the look of other Windows apps.
- `"skathi-mode"` is experimental: its output may change between releases. `"optimized"` is the stable mode.
- `SK_TEXT_RENDERING=optimized` (or `skathi-mode`) in the environment wins over the config and over `sk_app::embed::Builder::text_rendering`.
- [Text rendering](guides/text-rendering.md#two-rendering-modes) compares the two modes.

```json
{
  "textRendering": "optimized"
}
```

## Graphics

The GPU the whole app draws with. Read once at start; a change needs a restart.

### `gpu`

Which GPU the app draws with on a machine that has more than one. "default": the system's choice. "low-power": the one that uses the least power, the integrated GPU of a laptop. "high-performance": the fastest one. The --sk-adapter launch flag and the SK_ADAPTER environment variable decide over this.

- Type: `"default" | "low-power" | "high-performance"`
- Default: `"default"`
- New in 0.15: Arrived in 0.15.0.
- Platforms: Windows and Linux. macOS draws on the integrated GPU where a Mac has two, and Apple silicon has only one.
- Allowed values:
  - `"default"`: On Windows, the first GPU in the order Windows gives this app. The user can change that order for one app in Settings > System > Display > Graphics.
  - `"low-power"`
  - `"high-performance"`: For a game, a video editor or a heavy WebGPU app. It costs battery on a laptop.
- WebGPU uses the same GPU as the window, whatever `powerPreference` asks for.
- When there is no such GPU, or it cannot make a device, the app starts on the system's choice.
- On Windows, start the app with `--sk-adapter=1` or `--sk-adapter=nvidia` to try another GPU: an index in the list the host logs with `SK_LOG=info`, or a part of the name. `warp` is the software renderer. `SK_ADAPTER` in the environment does the same; the flag wins. The app does not see the flag in its arguments.
- A program that embeds Skathi can also [list the GPUs and pick one](embedding/gpu-setup.md).

```json
{
  "gpu": "high-performance"
}
```

## Launch

How a second launch and a link to the app's URL scheme reach the running app.

### `singleInstance`

A second launch hands its arguments to the running instance and exits. Default false.

- Type: `boolean`
- Default: `false`
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: supported since 0.2.0
- Details: [singleInstance in the Window API](window-api/config-single-instance.md)

```json
{
  "singleInstance": true
}
```

### `raiseOnSecondInstance`

With singleInstance, a second launch brings the running window to the front. Default true.

- Type: `boolean`
- Default: `true`
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- On Linux under Wayland, the compositor may only flag the window for attention instead of raising it.
- Details: [raiseOnSecondInstance in the Window API](window-api/config-raise-on-second-instance.md)

```json
{
  "raiseOnSecondInstance": false
}
```

### `protocols`

URL schemes the app registers for ("myapp" for myapp://...). Browser and Windows schemes (http, file, ms-*, ...) are refused. Use with singleInstance.

- Type: `string[]`
- Constraints: Each item: matches `/^\s*[A-Za-z][A-Za-z0-9+.-]{0,62}(:/*)?\s*$/`
- Platforms: Windows: the packaged exe registers each scheme for the current user at start (an MSIX-packaged app declares them in its AppxManifest instead). macOS: written into the bundle's `CFBundleURLTypes`, the development one's included; `appLaunch.registerProtocol()` makes the app the default for a scheme that other apps declare too. Linux: not registered yet. On Windows a dev host never registers them.
- Schemes are lowercased, and a trailing `:` or `://` is dropped.

```json
{
  "protocols": ["notes"]
}
```

## Build and packaging

Read by `sk build`, `sk publish` and `sk check`: what goes into the package, how the bundle is built, and for which OSes.

### `edition`

The set of APIs the app is built for, and so the host sk dev runs and sk build packs it into. "desktop": the whole engine on Windows, macOS and Linux. "iot": Linux devices (arm64 and x64, under Wayland) with one app on screen, without WebGPU, tray, global hotkeys, notifications, dialogs, gamepad or webview; its host is under the Business Source License. "mobile" is reserved: sk dev and sk build refuse it for now.

- Type: `"desktop" | "iot" | "mobile"`
- Default: `"desktop"`
- Allowed values:
  - `"desktop"`: The whole engine, on Windows, macOS and Linux.
  - `"iot"`: Linux devices under Wayland, with hosts for arm64 and x64. The host is under the [Business Source License](https://github.com/argon-chat/skathi/blob/master/iot/LICENSE), not Apache-2.0 or MIT, and `sk build` says so.
  - `"mobile"`: Reserved for iOS and Android; `sk dev` and `sk build` refuse it for now.
- An API the edition leaves out is missing the way it would be in a browser without it: `navigator.gpu` is undefined, Skathi objects such as `appTray` report `available: false`, and a `skathi:` module still imports but its calls throw.
- `sk build` warns when the app imports a `skathi:` module the edition's host does not have.
- [Editions](guides/editions.md) lists what each edition carries and how an app tells what it has.

```json
{
  "edition": "iot"
}
```

### `platforms`

The OSes sk publish packages for. Default: this OS only.

- Type: `("windows" | "macos" | "linux")[]`
- Default: the OS `sk publish` runs on
- Constraints: At least one item; no duplicates
- Allowed values:
  - `"windows"`
  - `"macos"`
  - `"linux"`

```json
{
  "platforms": ["windows", "macos"]
}
```

### `assets`

Directories or globs, relative to the app root, packaged with the app. Default: ["assets"].

- Type: `string[]`
- Default: `["assets"]`
- Constraints: Each item: not blank
- In a packaged app, `fetch()` and `<img>` resolve relative URLs from the package only; a file left out is a 404 with an advisory.

```json
{
  "assets": ["assets", "fonts/**/*.woff2"]
}
```

### `publicDir`

Vite's public/ directory, relative to the app root and inside it: its files are packaged keyed relative to it. false or absent: none.

- Type: `string | false`
- Default: `false`
- Constraints: Not empty
- A path that is not a directory is a warning, and nothing is packaged from it.

```json
{
  "publicDir": "public"
}
```

### `packs`

Assets in their own .skpk files beside the app, in order. A pack without "match" takes every asset no earlier pack took.

- Type: `object[]`
- Constraints: Each item: unknown keys are errors
- Pack names must be unique.

```json
{
  "packs": [{ "name": "fonts", "match": ["**/*.woff2"] }, { "name": "media" }]
}
```

#### `packs[].name`

The pack's file name, <name>.skpk: lowercase letters, digits, "-" or "_", not "app".

- Type: `string` (required)
- Constraints: Matches `/^[a-z0-9][a-z0-9_-]{0,63}$/`; not "app"

```json
{
  "packs": [{ "name": "fonts" }]
}
```

#### `packs[].match`

Globs over asset keys that go in this pack. Absent: the rest.

- Type: `string[]`
- Constraints: At least one item; each item: not blank

```json
{
  "packs": [{ "name": "fonts", "match": ["**/*.woff2"] }]
}
```

### `define`

Vite's define: global names replaced by these values in the bundle.

- Type: `Record<string, unknown>`
- As in Vite, a string value is inserted as code, so a string literal carries its own quotes: `"\"1.4.0\""`. Other values are inserted as JSON.
- `import.meta.env.*` keys also show up on `import.meta.env`. `--define KEY=VALUE` on the command line adds more.

```json
{
  "define": {
    "__APP_FLAVOR__": "\"beta\"",
    "import.meta.env.API_URL": "\"https://api.example.com\""
  }
}
```

### `aliases`

A bare module name and the app file, relative to the app root, standing in for it everywhere (the JS half of a native extension).

- Type: `Record<string, string>`
- Constraints: Each value: not empty
- The name must be a bare module name, and the file must exist. The engine's own modules cannot be aliased.

```json
{
  "aliases": { "native-sensors": "src/native/sensors.ts" }
}
```

### `aot`

true: sk build and sk publish compile the app's JavaScript to a native image the exe runs instead of interpreting it (Windows x64 only for now). sk check errors refuse the build. --aot and --no-aot override it; sk dev always runs the JavaScript.

- Type: `boolean`
- Default: `false`
- Platforms: Windows x64 only: building for another OS, or on another machine, needs `--no-aot`.

```json
{
  "aot": true
}
```

### `intl`

The ICU locale data sk build and sk publish ship on Windows and Linux. "full": every locale, as icu.skpk (about 12 MB) beside the app. "invariant": the root locale only: Intl and toLocale* format dates, numbers and lists the root way ("2024 M01 15", "1,234.5") whatever locale is asked for, localeCompare and Intl.Collator sort by the root order, Intl.DisplayNames returns the codes it is given, and Intl.Segmenter finds no words in Chinese, Japanese, Thai, Khmer, Lao or Burmese text. Nothing throws. sk dev and macOS always have every locale.

- Type: `"full" | "invariant"`
- Default: `"full"`
- Platforms: Windows and Linux. macOS apps use the system's ICU and always have every locale.
- Allowed values:
  - `"full"`
  - `"invariant"`
- `sk dev` always has every locale.
- With `"full"`, `icu.skpk` ships beside the exe and the app reads it at start. Without it, the app runs as if `"invariant"` and says so on stderr.
- [Best practices](guides/best-practices.md#choose-how-much-locale-data-to-ship) shows what changes in invariant mode.

```json
{
  "intl": "invariant"
}
```

### `publishDevtools`

true: sk publish keeps devtools (F12, the inspector) in the published app. Default false; sk build always has them.

- Type: `boolean`
- Default: `false`

```json
{
  "publishDevtools": true
}
```

### `publishJit`

false: an AOT sk publish for Windows x64 stamps the aot-nojit workload, whose engine has no JIT and no WebAssembly (about 14 MB smaller, no devtools). The app runs only from its native image, as an AOT app does anyway; SK_APP_ENGINE=jit is refused, and sk publish refuses an image that names WebAssembly. Default true. Since 0.6.

- Type: `boolean`
- Default: `true`
- Platforms: Windows x64, with `aot`.
- Read by `sk publish --aot`; debug builds and builds without AOT keep the JIT. `false` with `publishDevtools` is an error.
- The workload has no WebAssembly either: `sk publish` refuses an app whose image names `WebAssembly`, and lists where.
- [AOT compilation](guides/aot.md#ship-without-the-jit) gives the size and speed measured.

```json
{
  "publishJit": false
}
```

### `publishSingleFile`

true: sk publish writes one exe and nothing beside it. The ICU data and every asset (packs included) go into its payload, and with AOT (Windows x64) the native images become sections of the exe, mapped where they lie. Windows and Linux; a macOS app is a bundle and refuses it. Default false: they ship beside the exe. Since 0.6.

- Type: `boolean`
- Default: `false`
- Platforms: Windows and Linux. A macOS app is a bundle: `sk publish` refuses the option for macOS.
- Read by `sk publish` only; `sk build` keeps writing the files beside the exe.
- Without it, `sk publish` writes beside the exe `icu.skpk`, the `packs`, and with AOT `app.image.dll`. With it, all of them go inside the exe and nothing is written beside it.
- The native images stay uncompressed in the exe, so the exe grows by their size; nothing is expanded at start. [AOT compilation](guides/aot.md#one-file-publishsinglefile) has the measurements.

```json
{
  "publishSingleFile": true
}
```

### `trim`

Experimental. true: sk publish cuts WebGPU, Web Audio and Lottie out of the exe, each only when it finds no use of it in the app's code, and prints what left and why the rest stays. Windows x64, without publishDevtools; elsewhere every feature stays. Default false. --trim and --no-trim override it.

- Type: `boolean`
- Default: `false`
- New in 0.15: Arrived in 0.15.0.
- Platforms: Windows x64. On other systems `sk publish` keeps every feature and says so.
- Experimental: what it finds and cuts may still change. Try the published app before you ship it.
- Read by `sk publish` only; `sk dev` and `sk build` keep every feature. `sk publish --trim` turns it on for one build.
- Code that can make up a name at run time (`eval`, `window[name]`, `'sk-' + kind`, `import(url)`, a worker loaded by URL, `skathi:isolator`, `skathi:ffi`) keeps every feature that `remove` does not name.
- [Leave out features the app does not use](guides/best-practices.md#leave-out-features-the-app-does-not-use) has the sizes and what a removed feature does.

```json
{
  "trim": true
}
```

### `keep`

With trim: features that stay whatever the app's code shows: "webgpu", "webaudio", "lottie".

- Type: `string[]`
- Default: `[]`
- New in 0.15: Arrived in 0.15.0.

```json
{
  "keep": ["webgpu"]
}
```

### `remove`

With trim: features to take out whatever the app's code shows: "webgpu", "webaudio", "lottie". A use of one that is gone reads undefined and logs what to change.

- Type: `string[]`
- Default: `[]`
- New in 0.15: Arrived in 0.15.0.

```json
{
  "remove": ["lottie"]
}
```

### `check`

sk check settings.

- Type: `object`
- Constraints: Unknown keys are errors

```json
{
  "check": { "allow": { "SK2001": ["some-package", "src/legacy/**"] } }
}
```

#### `check.allow`

A check code and the package names or app-relative globs whose diagnostics of that code are not reported.

- Type: `Record<string, string[]>`
- Constraints: Keys match `/^SK[0-9]{4}$/`; each item: not empty
- An unknown code stops `sk check` with exit code 2. `sk explain --list` lists the codes.

```json
{
  "check": { "allow": { "SK2001": ["some-package", "src/legacy/**"] } }
}
```

## Windows exe

Stamped into the Windows exe by `sk build`. Read on every OS, so a typo fails the build everywhere.

### `windows`

The Windows exe. Unknown keys are errors.

- Type: `object`
- Constraints: Unknown keys are errors
- Platforms: Windows. `icon` and `copyright` also serve macOS when `macos` does not set them.

```json
{
  "windows": {
    "exeName": "Notes",
    "icon": "assets/icon.png",
    "company": "Example Ltd",
    "console": false
  }
}
```

#### `windows.exeName`

The exe's file name, without .exe. Default: productName.

- Type: `string`
- Default: `productName`
- Characters Windows does not allow in a file name are dropped.

```json
{
  "windows": { "exeName": "Notes" }
}
```

#### `windows.icon`

An .ico or a square .png, relative to the app root. Also the macOS icon unless macos.icon is set.

- Type: `string`
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Stamped at build time; it cannot change while the app runs.
- Without it, the build warns and the exe gets the default Windows icon.
- On Linux, the window's icon comes from the `.desktop` entry that matches the app's `id`.
- Details: [windows.icon in the Window API](window-api/config-windows-icon.md)

```json
{
  "windows": { "icon": "assets/icon.png" }
}
```

#### `windows.company`

CompanyName in the exe's version info.

- Type: `string`

```json
{
  "windows": { "company": "Example Ltd" }
}
```

#### `windows.copyright`

LegalCopyright in the exe's version info; also the macOS copyright unless macos.copyright is set.

- Type: `string`

```json
{
  "windows": { "copyright": "© 2026 Example Ltd" }
}
```

#### `windows.description`

FileDescription in the exe's version info.

- Type: `string`

```json
{
  "windows": { "description": "Notes for teams" }
}
```

#### `windows.sign`

Sign Windows binaries and MSIX packages after building them.

- Type: `object`
- Constraints: Unknown keys are errors; `provider = "pfx"` requires `file`; `provider = "windows-store"` requires `thumbprint`

```json
{
  "windows": { "sign": { "provider": "azure-key-vault", "credentials": "powershell" } }
}
```

##### `windows.sign.provider`

Where Skathi finds the code-signing certificate and its private key.

- Type: `"azure-key-vault" | "pfx" | "windows-store"` (required)
- Allowed values:
  - `"azure-key-vault"`
  - `"pfx"`
  - `"windows-store"`

```json
{
  "windows": { "sign": { "provider": "azure-key-vault" } }
}
```

##### `windows.sign.credentials`

Read Azure credentials from command options and SIGN_* variables, or from PowerShell SecretManagement.

- Type: `"direct" | "powershell"`
- Default: `"direct"`
- Allowed values:
  - `"direct"`
  - `"powershell"`

```json
{
  "windows": { "sign": { "provider": "azure-key-vault", "credentials": "powershell" } }
}
```

##### `windows.sign.file`

Path to the PKCS#12 file containing the code-signing certificate and private key. Required for pfx. Relative paths start at the app root.

- Type: `string`
- Constraints: Not blank

```json
{
  "windows": { "sign": { "provider": "pfx", "file": "../release-keys/notes.pfx" } }
}
```

##### `windows.sign.passwordEnv`

Name of the environment variable containing the PFX password.

- Type: `string`
- Default: `"SK_SIGN_PFX_PASSWORD"`
- Constraints: Matches `/^[A-Za-z_][A-Za-z0-9_]*$/`

```json
{
  "windows": {
    "sign": {
      "provider": "pfx",
      "file": "../release-keys/notes.pfx",
      "passwordEnv": "NOTES_SIGNING_PASSWORD"
    }
  }
}
```

##### `windows.sign.thumbprint`

SHA-1 thumbprint of the certificate in the Windows Personal (My) store. Required for windows-store.

- Type: `string`
- Constraints: Matches `/^[\s:\u200e]*(?:[0-9A-Fa-f][\s:\u200e]*){40}$/`

```json
{
  "windows": {
    "sign": {
      "provider": "windows-store",
      "thumbprint": "00112233445566778899AABBCCDDEEFF00112233"
    }
  }
}
```

##### `windows.sign.storeLocation`

Which Windows Personal (My) store contains the certificate.

- Type: `"CurrentUser" | "LocalMachine"`
- Default: `"CurrentUser"`
- Allowed values:
  - `"CurrentUser"`
  - `"LocalMachine"`

```json
{
  "windows": {
    "sign": {
      "provider": "windows-store",
      "thumbprint": "00112233445566778899AABBCCDDEEFF00112233",
      "storeLocation": "CurrentUser"
    }
  }
}
```

##### `windows.sign.timestampUrl`

The RFC 3161 timestamp endpoint.

- Type: `string`

```json
{
  "windows": {
    "sign": {
      "provider": "azure-key-vault",
      "timestampUrl": "http://timestamp.digicert.com"
    }
  }
}
```

#### `windows.console`

Build a console-subsystem exe that keeps its console window.

- Type: `boolean`
- Default: `false`
- `--console` on the command line does the same.

```json
{
  "windows": { "console": true }
}
```

#### `windows.shaderModel`

The shader model WebGPU runs at when no dxcompiler.dll is beside the exe, capped by what the GPU supports: the features of that model are offered and precompiled DXIL built for it or below runs, but WGSL compiled at run time fails; Skathi's own GPU work, such as showing a canvas, runs as usual. With a dxcompiler.dll beside the exe, WebGPU runs at the highest shader model it and the GPU support whether or not this is set. Absent, WGSL compiles with FXC at shader model 5.1.

- Type: `"6.0" | "6.1" | "6.2" | "6.3" | "6.4" | "6.5" | "6.6" | "6.7" | "6.8" | "6.9"`
- Allowed values:
  - `"6.0"`
  - `"6.1"`
  - `"6.2"`
  - `"6.3"`
  - `"6.4"`
  - `"6.5"`
  - `"6.6"`
  - `"6.7"`
  - `"6.8"`
  - `"6.9"`
- [Shader models on Windows](guides/gpu-shaders.md#shader-models-on-windows) lists the features each model brings.

```json
{
  "windows": { "shaderModel": "6.5" }
}
```

## macOS bundle

Written into the `.app` bundle's `Info.plist`. Read on every OS, so a typo fails the build everywhere.

### `macos`

The macOS .app bundle. Unknown keys are errors.

- Type: `object`
- Constraints: Unknown keys are errors
- Platforms: macOS.

```json
{
  "macos": {
    "bundleId": "com.example.notes",
    "category": "productivity",
    "minimumSystemVersion": "14.0"
  }
}
```

#### `macos.bundleId`

CFBundleIdentifier, reverse-DNS ("gl.argon.notes"). Default: id, with "_" as "-".

- Type: `string`
- Default: `id`, with `"_"` as `"-"`
- Constraints: Matches `/^\s*[A-Za-z0-9-]+(\.[A-Za-z0-9-]+)+\s*$/`

```json
{
  "macos": { "bundleId": "com.example.notes" }
}
```

#### `macos.exeName`

The bundle's name, <exeName>.app. Default: productName.

- Type: `string`
- Default: `productName`

```json
{
  "macos": { "exeName": "Notes" }
}
```

#### `macos.icon`

A square .png or an .icns, relative to the app root. Default: windows.icon.

- Type: `string`
- Default: `windows.icon`
- Platforms: Windows: not planned, macOS: supported, Linux: not planned
- It applies to macOS only; Windows uses `windows.icon`.
- Details: [macos.icon in the Window API](window-api/config-macos-icon.md)

```json
{
  "macos": { "icon": "assets/icon-mac.png" }
}
```

#### `macos.category`

LSApplicationCategoryType: "developer-tools" or "public.app-category.developer-tools".

- Type: `string`
- Constraints: Matches `/^\s*(public\.app-category\.)?[a-z]+(-[a-z]+)*\s*$/`
- A short name gets the `"public.app-category."` prefix.

```json
{
  "macos": { "category": "productivity" }
}
```

#### `macos.minimumSystemVersion`

LSMinimumSystemVersion. Default and lowest supported: 13.0.

- Type: `string`
- Default: `"13.0"`
- Constraints: Matches `/^\s*\d+(\.\d+){0,2}\s*$/`
- A version below 13.0 is a warning: the app would install on that macOS and then fail to load.

```json
{
  "macos": { "minimumSystemVersion": "14.0" }
}
```

#### `macos.copyright`

NSHumanReadableCopyright. Default: windows.copyright.

- Type: `string`
- Default: `windows.copyright`

```json
{
  "macos": { "copyright": "© 2026 Example Ltd" }
}
```

#### `macos.microphoneUsageDescription`

NSMicrophoneUsageDescription: why the app asks for the microphone.

- Type: `string`
- Without it, a microphone request is denied without a prompt. With it, the bundle also gets the audio input entitlement.
- `sk dev` runs the app from a dev `.app` with these descriptions and the bundle id `<bundleId>.dev`, so macOS asks there too. `sk create` writes them for the showcase.

```json
{
  "macos": { "microphoneUsageDescription": "Notes records voice memos." }
}
```

#### `macos.cameraUsageDescription`

NSCameraUsageDescription: why the app asks for the camera.

- Type: `string`
- Without it, a camera request is denied without a prompt. With it, the bundle also gets the camera entitlement.
- `sk dev` runs the app from a dev `.app` with these descriptions, so macOS asks there too.

```json
{
  "macos": { "cameraUsageDescription": "Notes scans documents with the camera." }
}
```

#### `macos.sign`

A codesign identity, "-" to sign ad hoc, or false to leave the bundle unsigned. Default: ad hoc where codesign exists.

- Type: `string | false`
- Default: ad hoc where `codesign` exists
- Constraints: Not blank
- An identity signs with the hardened runtime and a secure timestamp, as notarisation requires; ad hoc signs without either.

```json
{
  "macos": { "sign": "Developer ID Application: Example Ltd" }
}
```

#### `macos.entitlements`

Entitlements added to the ones sk build derives (the JIT, and the microphone and camera when their usage descriptions are set), applied when the app is signed with an identity under the hardened runtime. A key given here wins over a derived one.

- Type: `Record<string, boolean | string | string[]>`
- Default: the JIT, plus the microphone and camera when their usage descriptions are set
- Constraints: Keys match `/^[A-Za-z0-9][A-Za-z0-9.-]*$/`
- Ad hoc signing carries no entitlements, so these apply only with an identity in `macos.sign`.

```json
{
  "macos": { "entitlements": { "com.apple.security.network.client": true } }
}
```

## Installable packages

Read by `sk package`, which writes the installers, and by `sk check`, which reports a mistake in them as SK8001 or SK8002. The [packaging guide](guides/packaging.md) walks through each format.

### `package`

Installable packages written by sk package: who ships the app, its icon, file types and URL schemes, and the formats per OS. Unknown keys are errors.

- Type: `object`
- Constraints: Unknown keys are errors

```json
{
  "package": {
    "publisher": "Example Ltd",
    "id": "com.example.notes",
    "icon": "icon.png",
    "fileAssociations": [{ "extensions": ["note"], "name": "Notes document" }],
    "windows": {
      "msix": { "publisher": "CN=\"Example, Ltd.\", O=\"Example, Ltd.\", C=US" }
    }
  }
}
```

#### `package.displayName`

The name users see in the Start menu, Finder and the desktop entry. Default: productName.

- Type: `string`
- Constraints: Not empty

#### `package.publisher`

The person or company shipping the app, as users see it. Default: windows.company.

- Type: `string`
- Constraints: Not empty

```json
{
  "package": { "publisher": "Example Ltd" }
}
```

#### `package.id`

Reverse-DNS identity of the package ("com.example.notes"). Default: macos.bundleId when set, else id with "_" as "-".

- Type: `string`
- Constraints: Matches `/^\s*[A-Za-z0-9-]+(\.[A-Za-z0-9-]+)+\s*$/`

#### `package.version`

The packages' version: up to four numbers. Default: version without a prerelease part.

- Type: `string`
- Constraints: Matches `/^\s*v?\d+(\.\d+){0,3}([-+].*)?\s*$/`

#### `package.description`

One line about the app. Default: windows.description, else displayName.

- Type: `string`
- Constraints: Not empty

#### `package.copyright`

Default: windows.copyright, else macos.copyright, else "© <publisher>".

- Type: `string`
- Constraints: Not empty

#### `package.icon`

A square .png (512px or more) or an .ico, or a list of square .png files of different sizes, relative to the app root. Default: macos.icon or windows.icon.

- Type: `string | string[]`
- Constraints: Not empty; at least one item; each item: not empty
- 512px or more looks sharp everywhere: Windows tiles go up to 300px and macOS icons to 1024px.

```json
{
  "package": { "icon": "icon.png" }
}
```

#### `package.fileAssociations`

File types the installed app opens. The path of the opened file arrives in appLaunch.argv.

- Type: `object[]`
- Constraints: Each item: unknown keys are errors

##### `package.fileAssociations[].extensions`

Extensions without the dot ("note"). Each may appear in one association only.

- Type: `string[]` (required)
- Constraints: At least one item; each item: matches `/^\s*\.?[A-Za-z0-9][A-Za-z0-9_+-]{0,63}\s*$/`

```json
{
  "package": {
    "fileAssociations": [{ "name": "Notes document", "extensions": ["note", "notes"] }]
  }
}
```

##### `package.fileAssociations[].name`

The file type's name as users see it ("Notes document").

- Type: `string` (required)
- Constraints: Not empty

```json
{
  "package": {
    "fileAssociations": [{ "extensions": ["note", "notes"], "name": "Notes document" }]
  }
}
```

##### `package.fileAssociations[].mimeType`

The MIME type of these files ("application/x-notes").

- Type: `string`
- Constraints: Matches `/^\s*[A-Za-z0-9][\w.+-]*/[A-Za-z0-9][\w.+-]*\s*$/`

##### `package.fileAssociations[].role`

What the app does with these files; macOS shows it in Open With. Default: "editor".

- Type: `"editor" | "viewer" | "none"`
- Allowed values:
  - `"editor"`
  - `"viewer"`
  - `"none"`

```json
{
  "package": {
    "fileAssociations": [
      { "extensions": ["note", "notes"], "name": "Notes document", "role": "editor" }
    ]
  }
}
```

##### `package.fileAssociations[].icon`

A square .png for files of this type, relative to the app root. Default: the app's icon.

- Type: `string`
- Constraints: Not empty

#### `package.protocols`

URL schemes the installed package registers. Default: the top-level protocols, named after displayName.

- Type: `(string | object)[]`
- Constraints: Each item: matches `/^\s*[A-Za-z][A-Za-z0-9+.-]{0,62}(:/*)?\s*$/`; each item: an object requires `scheme`; each item: an object with unknown keys is an error

```json
{
  "package": { "protocols": [{ "scheme": "notes", "name": "Notes link" }] }
}
```

#### `package.out`

Where sk package writes, relative to the app root. Default: dist/package.

- Type: `string`
- Constraints: Not empty

#### `package.windows`

Packages for Windows. Unknown keys are errors.

- Type: `object`
- Constraints: Unknown keys are errors

##### `package.windows.formats`

What sk package writes on Windows. Default: ["msix"].

- Type: `"msix"[]`
- Allowed values:
  - `"msix"`

##### `package.windows.msix`

The MSIX package. Unknown keys are errors.

- Type: `object`
- Constraints: Unknown keys are errors

###### `package.windows.msix.publisher`

The subject of the certificate the package is signed with, exactly as Windows prints it: E=..., CN="Example, Ltd.", O=..., C=US. Required for MSIX.

- Type: `string`
- Constraints: Not empty
- Windows installs the package only when this equals the subject of the certificate it is signed with, character for character. `(Get-AuthenticodeSignature <signed file>).SignerCertificate.Subject` prints it.

```json
{
  "package": {
    "windows": {
      "msix": {
        "publisher": "E=support@example.com, CN=\"Example, Ltd.\", O=\"Example, Ltd.\", L=Springfield, C=US"
      }
    }
  }
}
```

###### `package.windows.msix.identityName`

The package name Windows identifies the app by: 3 to 50 letters, digits, "." and "-". Default: package.id.

- Type: `string`
- Constraints: Matches `/^\s*[A-Za-z0-9.-]{3,50}\s*$/`

###### `package.windows.msix.architecture`

The processor the package is for. Default: the architecture sk runs on.

- Type: `"x64" | "arm64" | "x86" | "neutral"`
- Allowed values:
  - `"x64"`
  - `"arm64"`
  - `"x86"`
  - `"neutral"`

```json
{
  "package": { "windows": { "msix": { "architecture": "x64" } } }
}
```

###### `package.windows.msix.minVersion`

The oldest Windows that installs the package.

- Type: `string`
- Default: `"10.0.17763.0"`
- Constraints: Matches `/^\s*\d{1,5}\.\d{1,5}\.\d{1,5}\.\d{1,5}\s*$/`

###### `package.windows.msix.maxVersionTested`

The newest Windows the app was tested on.

- Type: `string`
- Default: `"10.0.26100.0"`
- Constraints: Matches `/^\s*\d{1,5}\.\d{1,5}\.\d{1,5}\.\d{1,5}\s*$/`

###### `package.windows.msix.capabilities`

What the package declares beside runFullTrust; list a device the app uses (microphone, webcam, location) so Windows shows the app's own switch for it in the privacy settings from installation rather than after its first use.

- Type: `("internetClient" | "internetClientServer" | "privateNetworkClientServer" | "documentsLibrary" | "picturesLibrary" | "videosLibrary" | "musicLibrary" | "removableStorage" | "enterpriseAuthentication" | "sharedUserCertificates" | "userAccountInformation" | "contacts" | "appointments" | "broadFileSystemAccess" | "unvirtualizedResources" | "allowElevation" | "microphone" | "webcam" | "location" | "bluetooth" | "proximity" | "radios" | "serialcommunication" | "usb" | "humaninterfacedevice" | "gazeInput")[]`
- Allowed values:
  - `"internetClient"`
  - `"internetClientServer"`
  - `"privateNetworkClientServer"`
  - `"documentsLibrary"`
  - `"picturesLibrary"`
  - `"videosLibrary"`
  - `"musicLibrary"`
  - `"removableStorage"`
  - `"enterpriseAuthentication"`
  - `"sharedUserCertificates"`
  - `"userAccountInformation"`
  - `"contacts"`
  - `"appointments"`
  - `"broadFileSystemAccess"`
  - `"unvirtualizedResources"`
  - `"allowElevation"`
  - `"microphone"`
  - `"webcam"`
  - `"location"`
  - `"bluetooth"`
  - `"proximity"`
  - `"radios"`
  - `"serialcommunication"`
  - `"usb"`
  - `"humaninterfacedevice"`
  - `"gazeInput"`

```json
{
  "package": { "windows": { "msix": { "capabilities": ["microphone", "webcam"] } } }
}
```

###### `package.windows.msix.background`

The tile background: "transparent" or #rrggbb.

- Type: `string`
- Default: `"transparent"`
- Constraints: Matches `/^\s*(transparent|#[0-9a-fA-F]{6})\s*$/`

###### `package.windows.msix.appInstaller`

Also write <identityName>.appinstaller, through which installed copies update from url. Unknown keys are errors.

- Type: `object`
- Constraints: Unknown keys are errors

```json
{
  "package": {
    "windows": {
      "msix": { "appInstaller": { "url": "https://downloads.example.com/notes" } }
    }
  }
}
```

###### `package.windows.msix.appInstaller.url`

The https folder the .msix and the .appinstaller are uploaded to.

- Type: `string` (required)
- Constraints: Matches `/^\s*https://\S+$/`

```json
{
  "package": {
    "windows": {
      "msix": { "appInstaller": { "url": "https://downloads.example.com/notes" } }
    }
  }
}
```

###### `package.windows.msix.appInstaller.hoursBetweenUpdateChecks`

Hours between checks for an update, 0 to 255.

- Type: `integer`
- Default: `24`
- Constraints: >= 0

###### `package.windows.msix.appInstaller.showPrompt`

Ask the user before updating on launch.

- Type: `boolean`
- Default: `false`

```json
{
  "package": {
    "windows": {
      "msix": {
        "appInstaller": {
          "url": "https://downloads.example.com/notes",
          "showPrompt": true
        }
      }
    }
  }
}
```

###### `package.windows.msix.appInstaller.updateBlocksActivation`

Wait for a found update to install before the app starts.

- Type: `boolean`
- Default: `false`

```json
{
  "package": {
    "windows": {
      "msix": {
        "appInstaller": {
          "url": "https://downloads.example.com/notes",
          "updateBlocksActivation": true
        }
      }
    }
  }
}
```

#### `package.macos`

Packages for macOS. Unknown keys are errors.

- Type: `object`
- Constraints: Unknown keys are errors

##### `package.macos.formats`

What sk package writes on macOS. Default: ["dmg"].

- Type: `"dmg"[]`
- Allowed values:
  - `"dmg"`

##### `package.macos.dmg`

The disk image: the app, a link to Applications and the Finder window they open in. Unknown keys are errors.

- Type: `object`
- Constraints: Unknown keys are errors
- Platforms: macOS: hdiutil, codesign and notarytool run on a Mac only.

```json
{
  "package": {
    "macos": {
      "dmg": {
        "window": { "width": 660, "height": 400 },
        "background": "packaging/dmg-background.png",
        "notarize": { "keychainProfile": "notes-notary" }
      }
    }
  }
}
```

###### `package.macos.dmg.volumeName`

The name of the mounted volume, shown in Finder's sidebar and window title. Default: package.displayName.

- Type: `string`
- Constraints: Matches `/^[^:/]+$/`

###### `package.macos.dmg.fileName`

The image's file name without .dmg; {arch} is replaced by arm64 or x64. Default: "<displayName>-<version>-{arch}".

- Type: `string`
- Constraints: Matches `/^[^:/\\]+$/`

```json
{
  "package": { "macos": { "dmg": { "fileName": "Notes-{arch}" } } }
}
```

###### `package.macos.dmg.format`

The compression: ULFO (LZFSE), ULMO (LZMA, smaller, slower to build), UDZO (zlib) or UDBZ (bzip2). Default: ULFO.

- Type: `"ULFO" | "ULMO" | "UDZO" | "UDBZ"`
- Allowed values:
  - `"ULFO"`: LZFSE: quick to open, macOS 10.11 and later.
  - `"ULMO"`: LZMA: the smallest file, macOS 10.15 and later.
  - `"UDZO"`: zlib at its highest level: opens on any macOS.
  - `"UDBZ"`: bzip2.

```json
{
  "package": { "macos": { "dmg": { "format": "ULFO" } } }
}
```

###### `package.macos.dmg.window`

The Finder window, in points: its top-left corner on screen and its size. Default: { "x": 200, "y": 120, "width": 660, "height": 400 }.

- Type: `object`
- Constraints: Unknown keys are errors

```json
{
  "package": {
    "macos": {
      "dmg": { "window": { "x": 200, "y": 120, "width": 660, "height": 400 } }
    }
  }
}
```

###### `package.macos.dmg.window.x`

The window's left edge on screen.

- Type: `integer`
- Constraints: >= 0

###### `package.macos.dmg.window.y`

The window's top edge on screen.

- Type: `integer`
- Constraints: >= 0

###### `package.macos.dmg.window.width`

The window's width.

- Type: `integer`
- Constraints: >= 200

###### `package.macos.dmg.window.height`

The window's height.

- Type: `integer`
- Constraints: >= 150

###### `package.macos.dmg.iconSize`

The icons' size in points. Default: 128.

- Type: `integer`
- Constraints: >= 16

###### `package.macos.dmg.textSize`

The labels' size in points. Default: 13.

- Type: `integer`
- Constraints: >= 10

###### `package.macos.dmg.appPosition`

The centre of the app's icon, in points from the window's top-left corner. Default: { "x": 180, "y": 170 }.

- Type: `object`
- Constraints: Unknown keys are errors

```json
{
  "package": { "macos": { "dmg": { "appPosition": { "x": 180, "y": 170 } } } }
}
```

###### `package.macos.dmg.appPosition.x`

- Type: `integer` (required)
- Constraints: >= 0

###### `package.macos.dmg.appPosition.y`

- Type: `integer` (required)
- Constraints: >= 0

###### `package.macos.dmg.applicationsPosition`

The centre of the Applications link's icon. Default: { "x": 480, "y": 170 }.

- Type: `object`
- Constraints: Unknown keys are errors

```json
{
  "package": { "macos": { "dmg": { "applicationsPosition": { "x": 480, "y": 170 } } } }
}
```

###### `package.macos.dmg.applicationsPosition.x`

- Type: `integer` (required)
- Constraints: >= 0

###### `package.macos.dmg.applicationsPosition.y`

- Type: `integer` (required)
- Constraints: >= 0

###### `package.macos.dmg.background`

A PNG or TIFF drawn behind the icons, relative to the app root, the size of the window. A <name>@2x.png beside a PNG is used on Retina screens.

- Type: `string`
- Constraints: Not empty
- Make it the window's size; `background@2x.png` beside `background.png`, twice the size, is joined into one TIFF for Retina screens.

```json
{
  "package": { "macos": { "dmg": { "background": "packaging/dmg-background.png" } } }
}
```

###### `package.macos.dmg.backgroundColor`

The window's colour as #rrggbb when there is no background image.

- Type: `string`
- Constraints: Matches `/^#[0-9a-fA-F]{6}$/`

```json
{
  "package": { "macos": { "dmg": { "backgroundColor": "#f4f1ea" } } }
}
```

###### `package.macos.dmg.volumeIcon`

Give the mounted volume the app's icon. Default: true.

- Type: `boolean`

```json
{
  "package": { "macos": { "dmg": { "volumeIcon": true } } }
}
```

###### `package.macos.dmg.sign`

A codesign identity for the image, or false to leave it unsigned. Default: macos.sign when it is an identity; an ad hoc app gives an unsigned image.

- Type: `string | false`
- Constraints: Not empty
- A signed image is what notarisation and Gatekeeper expect; the app inside is signed by `sk build` either way.

```json
{
  "package": {
    "macos": { "dmg": { "sign": "Developer ID Application: Example Ltd (TEAM123456)" } }
  }
}
```

###### `package.macos.dmg.notarize`

Notarise the app and the image with notarytool and staple the tickets to both. Credentials are a keychain profile or an App Store Connect API key named by environment variables, never the key itself. Default: off.

- Type: `false | object`
- Constraints: An object with unknown keys is an error
- Needs the app signed with a Developer ID Application identity in `macos.sign`. The app is notarised first and its ticket stapled, then the image is notarised and stapled.
- A literal key, or a path to one, in `apiKey` is an error: name a variable as `"env:NAME"` that holds the `.p8` file's path or its contents.

```json
{
  "package": {
    "macos": {
      "dmg": {
        "notarize": {
          "apiKey": "env:ASC_API_KEY",
          "apiKeyId": "env:ASC_API_KEY_ID",
          "apiIssuer": "env:ASC_API_ISSUER"
        }
      }
    }
  }
}
```

###### `package.macos.dmg.notarize.keychainProfile`

A profile saved with xcrun notarytool store-credentials.

- Type: `string`
- Constraints: Not empty

###### `package.macos.dmg.notarize.keychain`

The keychain holding the profile. Default: the login keychain.

- Type: `string`

###### `package.macos.dmg.notarize.apiKey`

"env:NAME": the variable holding the .p8 file's path or its contents.

- Type: `string`
- Constraints: Matches `/^env:[A-Za-z_][A-Za-z0-9_]*$/`

###### `package.macos.dmg.notarize.apiKeyId`

The key's id, or "env:NAME".

- Type: `string`
- Constraints: Not empty

###### `package.macos.dmg.notarize.apiIssuer`

The issuer id, or "env:NAME".

- Type: `string`
- Constraints: Not empty

#### `package.linux`

Packages for Linux. Unknown keys are errors.

- Type: `object`
- Constraints: Unknown keys are errors

##### `package.linux.formats`

What sk package writes on Linux. Default: ["appimage"].

- Type: `"appimage"[]`
- Allowed values:
  - `"appimage"`

##### `package.linux.appimage`

The AppImage: the AppImage runtime followed by a squashfs of the app, its desktop entry and icons. Unknown keys are errors.

- Type: `object`
- Constraints: Unknown keys are errors
- Written on any OS: `sk package` builds the squashfs itself and needs neither `mksquashfs` nor `appimagetool`.
- The image runs where the host's glibc does; `sk package` prints the version and the distributions that have it.

```json
{
  "package": {
    "linux": {
      "appimage": {
        "categories": ["Office"],
        "updateInformation": "gh-releases-zsync|example|notes|latest|Notes-*-x86_64.AppImage.zsync"
      }
    }
  }
}
```

###### `package.linux.appimage.categories`

Desktop Menu categories for the desktop entry; include a main one such as Office or Development. Default: ["Utility"].

- Type: `string[]`
- Constraints: At least one item; each item: matches `/^[A-Za-z0-9-]+$/`

```json
{
  "package": { "linux": { "appimage": { "categories": ["Office", "TextEditor"] } } }
}
```

###### `package.linux.appimage.compression`

How the squashfs is compressed: zstd (as appimagetool) or gzip (larger, quicker to write). Default: "zstd".

- Type: `"zstd" | "gzip"`
- Allowed values:
  - `"zstd"`: Smaller, what appimagetool writes.
  - `"gzip"`: About a tenth larger, quicker to write.

```json
{
  "package": { "linux": { "appimage": { "compression": "zstd" } } }
}
```

###### `package.linux.appimage.runtime`

A local AppImage type-2 runtime file, for builds without network access. Default: the pinned runtime, downloaded once and cached.

- Type: `string`
- The pinned runtime is `runtime-x86_64` or `runtime-aarch64` of the AppImage/type2-runtime release 20251108, checked by SHA-256 and cached beside the hosts.

```json
{
  "package": { "linux": { "appimage": { "runtime": "packaging/runtime-x86_64" } } }
}
```

###### `package.linux.appimage.updateInformation`

Update information embedded in the image, read by AppImageUpdate and other updaters: zsync|<url>, gh-releases-zsync|<owner>|<repo>|<tag>|<file pattern> or pling-v1-zsync|<id>|<file pattern>. With zsyncmake on PATH, sk package also writes <image>.zsync.

- Type: `string`
- Constraints: Matches `/^(zsync|gh-releases-zsync|pling-v1-zsync)\|/`

```json
{
  "package": {
    "linux": {
      "appimage": {
        "updateInformation": "gh-releases-zsync|example|notes|latest|Notes-*-x86_64.AppImage.zsync"
      }
    }
  }
}
```

###### `package.linux.appimage.signKey`

A GnuPG key (id, fingerprint or e-mail) that signs the image; the signature and the public key are embedded in it. Needs gpg on PATH. Default: unsigned.

- Type: `string`
- Signed as appimagetool signs: a detached signature of the image's SHA-256, checked by AppImageUpdate.

```json
{
  "package": { "linux": { "appimage": { "signKey": "release@example.com" } } }
}
```

###### `package.linux.appimage.license`

The app's license as an SPDX expression, for the AppStream metainfo.

- Type: `string`

```json
{
  "package": { "linux": { "appimage": { "license": "MIT" } } }
}
```

###### `package.linux.appimage.homepage`

The app's web page, for the AppStream metainfo.

- Type: `string`
- Constraints: Matches `/^https?:///`

```json
{
  "package": { "linux": { "appimage": { "homepage": "https://example.com/notes" } } }
}
```

###### `package.linux.appimage.fileName`

The image's file name. Default: "<displayName>-<version>-<x86_64|aarch64>.AppImage", spaces in the name replaced by _.

- Type: `string`
- Constraints: Matches `/^[^/\\]+\.AppImage$/`

```json
{
  "package": { "linux": { "appimage": { "fileName": "Notes-x86_64.AppImage" } } }
}
```

## Other keys

### `svelte`

Svelte compiler options.

- Type: `object`
- Constraints: Unknown keys are errors

#### `svelte.renderer`

The DOM renderer supports the full Skathi feature set. The experimental native renderer requires Svelte 5.59.0 or later in major 5.

- Type: `"dom" | "native"`
- Default: `"dom"`
- Allowed values:
  - `"dom"`
  - `"native"`

```json
{
  "svelte": { "renderer": "native" }
}
```

### `memory`

How much memory the allocators in the process keep in reserve. "default": freed memory is held for a moment to be reused, and a page is committed whole when it is taken. "low": a page is committed as it fills and freed memory goes back to the system at once, in the JS engine's allocator and in a GPU driver's that reads the same settings (NVIDIA's does). Less memory, slower bursts of allocation. The SK_MEMORY environment variable, set to low or default, decides over this.

- Type: `"default" | "low"`
- Default: `"default"`
- Allowed values:
  - `"default"`
  - `"low"`

```json
{
  "memory": "low"
}
```

### `permissions`

What the app's code may reach outside the web platform. Without it the app has only its own folders through skathi:fs, and nothing of the rest. An embedded app has what its embedder allows instead.

- Type: `object`
- Constraints: Unknown keys are errors

#### `permissions.ffi`

The libraries skathi:ffi may load. dlopen() takes a name from this list and nothing else.

- Type: `object[]`
- Constraints: Each item: unknown keys are errors

##### `permissions.ffi[].name`

What dlopen() takes: letters, digits, ".", "_" and "-".

- Type: `string` (required)

##### `permissions.ffi[].path`

Where the library is. "$APP/<path>": a file in the app's folder, which sk build copies beside the executable at the same path. "$SYSTEM/<name>": a library the system's loader finds in its own folders. Without an extension, .dll, .dylib or .so is added, and outside Windows lib<name> is tried too. An object gives a path for each of windows, macos and linux; a platform left out does not have the library.

- Type: `unknown` (required)

#### `permissions.ffiAddress`

Lets code make a NativePointer from a bare address with NativePointer.fromAddress(). Without it a pointer comes only from a call or from a buffer.

- Type: `boolean`
- Default: `false`

```json
{
  "permissions": { "ffiAddress": true }
}
```

#### `permissions.process`

The programs skathi:process may start. Granting an entry lets the app's code, and anything that runs in it, start that program with the user's rights, outside the app's sandbox; with "args": true it also chooses every argument. Process.spawn() takes a name from this list, or an absolute path an entry resolves to, and nothing else. Programs start without a shell.

- Type: `object[]`
- Constraints: Each item: unknown keys are errors

##### `permissions.process[].name`

What Process.spawn() takes: letters, digits, ".", "_" and "-", not starting with ".".

- Type: `string` (required)

##### `permissions.process[].path`

Where the program is. "$APP/<path>": a file in the app's folder, which sk build copies beside the executable at the same path. "$SYSTEM/<name>": System32 on Windows; /usr/bin, /bin, /usr/sbin or /sbin elsewhere. "$PATH/<name>": the first match on PATH when the program starts (sk check warns, SK6004). Or an absolute path. On Windows .exe is added when there is no extension, and only .exe files start: never .bat, .cmd or scripts. An object gives a path for each of windows, macos and linux; a platform left out does not have the program.

- Type: `unknown` (required)

##### `permissions.process[].args`

The arguments it may take. Left out or false: none. true: any (sk check warns, SK6004). A list: exactly as many arguments as rules, each a string the argument must equal or { "pattern": "<regular expression>" } the whole argument must match.

- Type: `boolean | (string | object)[]`
- Constraints: Each item: an object requires `pattern`; each item: an object with unknown keys is an error

#### `permissions.fs`

The paths skathi:fs may reach besides the app's own folders (dirs.data, config, cache, logs, temp), which need no entry. A folder covers everything under it; there are no patterns. The folders the host keeps for itself (storage, caches, the WebView profile) stay closed whatever is listed.

- Type: `object`
- Constraints: Unknown keys are errors

##### `permissions.fs.read`

Paths the app may read.

- Type: `(string | object)[]`
- Constraints: Each item: an object with unknown keys is an error

##### `permissions.fs.write`

Paths the app may write, and read: a path here need not be repeated under read.

- Type: `(string | object)[]`
- Constraints: Each item: an object with unknown keys is an error

#### `permissions.serial`

The serial ports skathi:serial may open. A port is allowed when a rule names the path given to serial.open(), the device a link there leads to (/dev/serial/by-id/… to /dev/ttyUSB0), or a link in /dev/serial that leads to the device. "*" in a rule stands for the rest of a name and never for a "/" ("/dev/ttyUSB*", "COM1*"); "*" alone, "/dev/*" or "COM*" allows any serial port (sk check warns, SK6010). A { "usb": { "vendorId": "0403", "productId": "6001", "serialNumber": "A50285BI" } } rule allows the ports of that USB device under any name. serial.list() and the connect and disconnect events show only the ports the rules allow. Only ports with a device behind them open: never a terminal, /dev/tty or a pseudo-terminal.

- Type: `(string | object | object)[]`
- Constraints: Each item: not empty; each item: an object with unknown keys is an error; each item: an object requires `usb`; each item: an object with unknown keys is an error

#### `permissions.hid`

The USB HID devices skathi:hid may open, each rule naming an interface by its USB ids. A rule with usagePage, and usage, opens only the collections that have them. Keyboards, mice, touch screens and security keys never open, whatever the rules say. hid.list() and the connect and disconnect events show only the devices and collections the rules allow.

- Type: `object[]`
- Constraints: Each item: unknown keys are errors

##### `permissions.hid[].vendorId`

Four hex digits, as lsusb and Device Manager print it: "1209".

- Type: `string` (required)
- Constraints: Matches `/^[0-9a-fA-F]{4}$/`

##### `permissions.hid[].productId`

Four hex digits: "0001".

- Type: `string`
- Constraints: Matches `/^[0-9a-fA-F]{4}$/`

##### `permissions.hid[].serialNumber`

The device's USB serial number, exactly as the device reports it; Windows reports it in capitals and compares it without letter case.

- Type: `string`
- Constraints: Not empty

##### `permissions.hid[].interface`

The USB interface number, for a device with several HID interfaces.

- Type: `integer`
- Constraints: >= 0

##### `permissions.hid[].usagePage`

Four hex digits: only the collections of this usage page open ("ff00" for a vendor page, "008c" for a barcode scanner).

- Type: `string`
- Constraints: Matches `/^[0-9a-fA-F]{4}$/`

##### `permissions.hid[].usage`

Four hex digits: only the collections of this usage, on usagePage, open.

- Type: `string`
- Constraints: Matches `/^[0-9a-fA-F]{4}$/`

#### `permissions.usb`

The USB devices skathi:usb may open, each rule naming a device by its USB ids. An app claims an interface a rule lists (every interface without "interfaces"), and an interface of a protected class (audio, cdc, dfu, hid, mass-storage, printer, smart-card, video, wireless) only when the rule names the class in "protectedInterfaces". Hubs, security keys and HID interfaces with a keyboard, a pointer or a security key never open, whatever the rules say. usb.list() and the connect and disconnect events show only the devices the rules allow.

- Type: `object[]`
- Constraints: Each item: unknown keys are errors

##### `permissions.usb[].vendorId`

Four hex digits, as lsusb and Device Manager print it: "1209".

- Type: `string` (required)
- Constraints: Matches `/^[0-9a-fA-F]{4}$/`

##### `permissions.usb[].productId`

Four hex digits: "0001".

- Type: `string`
- Constraints: Matches `/^[0-9a-fA-F]{4}$/`

##### `permissions.usb[].serialNumber`

The device's USB serial number, exactly as the device reports it; Windows reports it in capitals and compares it without letter case.

- Type: `string`
- Constraints: Not empty

##### `permissions.usb[].interfaces`

The interface numbers the app may claim; without it, every interface that is not of a protected class.

- Type: `integer[]`
- Constraints: Each item: >= 0

##### `permissions.usb[].protectedInterfaces`

Protected classes the app may claim on this device: "mass-storage" reads a disk past permissions.fs, "cdc" a serial port past permissions.serial, "dfu" changes the firmware.

- Type: `("audio" | "cdc" | "dfu" | "hid" | "mass-storage" | "printer" | "smart-card" | "video" | "wireless")[]`
- Constraints: No duplicates
- Allowed values:
  - `"audio"`
  - `"cdc"`
  - `"dfu"`
  - `"hid"`
  - `"mass-storage"`
  - `"printer"`
  - `"smart-card"`
  - `"video"`
  - `"wireless"`

#### `permissions.network`

Where the sockets of skathi:network may connect. Without it TcpSocket.connect() rejects with EFORBIDDEN. This is not a network sandbox: fetch, WebSocket and EventSource are not limited by it. Reading the connection status with network needs no permission.

- Type: `object`
- Constraints: Unknown keys are errors

##### `permissions.network.tcp`

The destinations TcpSocket.connect() may reach, each "host:port", checked before the name is resolved. The host is an IPv4 address ("192.168.1.50"), an IPv6 address in brackets ("[fe80::1]"), a subnet ("10.20.0.0/16", "[fd00::/8]"), a name ("broker.example.com", compared without case and without a trailing dot; other scripts in punycode), "*." and a name for every name at any depth under it but not the name itself ("*.plant.local"), or "*" for any host. A name rule does not open IP addresses, nor an address rule names; where a name resolves to is not checked. The port is a number, a range ("5000-5010") or "*". An IPv4-mapped IPv6 address is matched as its IPv4 address, and the zone of a link-local address is ignored. sk check warns about a rule that opens any host (SK6014).

- Type: `string[]`
- Constraints: Each item: at least 3 characters

#### `permissions.media`

The capture permissions a host built without dialogs grants when the app asks; it denies the rest, and never shows a window, on every platform including Linux. A host with dialogs keeps its platform's consent: it asks the user on Windows and macOS, and grants on Linux.

- Type: `("microphone" | "camera")[]`
- Constraints: No duplicates
- Allowed values:
  - `"microphone"`
  - `"camera"`

### `sentry`

Where skathi-sentry upload sends the release and the source maps sk publish writes to .sk/symbols in the release folder. The token comes from SENTRY_AUTH_TOKEN.

- Type: `object`
- Constraints: Unknown keys are errors

#### `sentry.url`

The Sentry server. Default: https://sentry.io/.

- Type: `string`

#### `sentry.org`

The organization slug.

- Type: `string`

#### `sentry.project`

The project slug.

- Type: `string`
