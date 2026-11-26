# appWindow.setWindowButtonsVisible()

> Shows or hides the main window’s caption buttons.

Source: https://skathi.land/window-api/set-window-buttons-visible/

- Kind: Method (Main window)
- Status in Skathi: Partial since 0.6.0
- Platforms: Windows: partial, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.setWindowButtonsVisible(visible: boolean, options?: { fade?: number }): void
```

## Behavior

- On macOS this controls the three AppKit traffic lights. Showing them restores their position for the current title-bar height or the coordinates set by setTrafficLightPosition(). Skathi updates their tracking areas and cursor rects after placement.
- Pass a nonnegative fade duration in milliseconds to match a CSS opacity transition. The buttons stay interactive during a fade out and disappear from hit testing and geometry when it finishes. Reversing a fade starts at the current opacity. Reduced motion changes visibility immediately.
- On Windows and Linux this controls the host-drawn cluster enabled by titleBarOverlay. The desktop controls its own standard title bar. The visibility preference survives a change of title-bar height or a round trip through fullscreen.

## Related

- [appWindow.getWindowButtonsRect()](get-window-buttons-rect.md)
- [appWindow.setTitleBarOverlay()](set-title-bar-overlay.md)
