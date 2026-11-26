# appWindow.opacity

> Sets the opacity of the entire native window.

Source: https://skathi.land/window-api/opacity/

- Kind: Property (Main window)
- Status in Skathi: Partial since 0.6.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.opacity: number
```

## Behavior

- Use 0 for transparent and 1 for opaque. A fade restores this target opacity when the window is shown again. Direct writes cancel an active fade.
- Windows uses layered window alpha, macOS uses AppKit alphaValue and X11 requests compositor opacity. Wayland uses the compositor’s normal opacity.
