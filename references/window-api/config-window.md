# window

> The block of `sk.config.json` that describes the main window as it opens.

Source: https://skathi.land/window-api/config-window/

- Kind: Config option (Startup configuration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{
  "window": {
    "title": string,
    "width": number,
    "height": number,
    "minWidth": number,
    "minHeight": number,
    "x": number,
    "y": number,
    "center": boolean,
    "monitor": "primary" | "cursor" | number,
    "titleBarStyle": "hidden" | "default" | "hiddenInset",
    "titleBarHeight": number,
    "titleBarFallback": boolean,
    "titleBarOverlay": boolean | { "height"?: number, "color"?: string, "symbolColor"?: string },
    "backdrop": string,
    "corner": "system" | "none" | "small" | "round" | number,
    "theme": "system" | "light" | "dark",
    "resizable": boolean,
    "minimizable": boolean,
    "alwaysOnTop": boolean,
    "hdrOutput": boolean,
    "visibleOnAllWorkspaces": boolean,
    "opacity": number,
    "focus": "raise",
    "devtools": boolean
  }
}
```

## Behavior

- It is read once when the window opens; a change needs a restart.
- The window opens centered on the primary display, unless `x`, `y` and `monitor` place it elsewhere. No key sets a maximized, fullscreen or hidden start.
- An unknown key is ignored without a warning. A value of the wrong type keeps the default.
- The environment variable `SK_WINDOW=1280x800` overrides `width` and `height`.
- Changing the window later is done through `appWindow` and `defineWindow()`.

## Examples

### A note-taking app with its own title bar

```ts
{
  "name": "notes",
  "window": {
    "title": "Notes",
    "width": 960,
    "height": 640,
    "minWidth": 480,
    "minHeight": 320,
    "titleBarStyle": "hidden",
    "titleBarFallback": false,
    "backdrop": "mica"
  }
}
```

## Edge cases

- Nothing saves the window's size or position between launches. Store `appWindow.getBounds()` and restore it with `setBounds()`.

## Related

- [defineWindow()](define-window.md)
- [window.titleBarStyle](config-window-title-bar-style.md)
- [window.width](config-window-width.md)
- [appWindow](app-window.md)
