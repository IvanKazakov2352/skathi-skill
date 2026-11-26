# appWindow.setMinSize()

> Sets the minimum client size in CSS pixels while the main window is open.

Source: https://skathi.land/window-api/set-min-size/

- Kind: Method (Main window)
- Status in Skathi: Supported since 0.6.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.setMinSize({ width, height } | null): void
```

## Behavior

- A larger minimum immediately grows a windowed client. Use zero for an unconstrained axis. The same limit applies to dragging and programmatic bounds. Passing null clears the startup or runtime minimum.
- Windows 11 snap layouts can reject windows whose minimum width exceeds 500 effective pixels.
