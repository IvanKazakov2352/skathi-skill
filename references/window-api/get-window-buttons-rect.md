# appWindow.getWindowButtonsRect()

> Reads the bounds of the visible caption buttons in the window.

Source: https://skathi.land/window-api/get-window-buttons-rect/

- Kind: Method (Main window)
- Status in Skathi: Partial since 0.6.0
- Platforms: Windows: partial, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.getWindowButtonsRect(): { x: number; y: number; width: number; height: number } | null
```

## Behavior

- Coordinates are CSS pixels from the top left of the native content area. The rectangle encloses the whole cluster, including the spaces between buttons. The getter returns null while the cluster is hidden or unavailable. A standard macOS title bar can have a negative y relative to the content.
- For a custom title bar covering the viewport, compare pointer clientX and clientY against this rectangle before hiding the cursor or starting an idle animation. Read it again after geometrychange.

## Related

- [appWindow.setWindowButtonsVisible()](set-window-buttons-visible.md)
- [appWindow.setTrafficLightPosition()](set-traffic-light-position.md)
