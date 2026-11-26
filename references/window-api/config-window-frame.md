# window.frame

> The Electron option for a frameless window; `false` only prints an advisory.

Source: https://skathi.land/window-api/config-window-frame/

- Kind: Config option (Startup configuration)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "frame": boolean } }
```

## Behavior

- A frameless window would lose its shadow, its animations and its resize edges, so Skathi keeps the frame.
- It does not change `titleBarStyle`: with `"default"`, the OS title bar stays.

## Instead

Keep the default `titleBarStyle: "hidden"`, which hides the OS title bar and keeps the frame, and draw the title bar in the app.

## Related

- [window.titleBarStyle](config-window-title-bar-style.md)
