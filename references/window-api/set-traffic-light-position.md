# appWindow.setTrafficLightPosition()

> Places the macOS caption buttons in the title bar.

Source: https://skathi.land/window-api/set-traffic-light-position/

- Kind: Method (Main window)
- Status in Skathi: Partial since 0.6.0
- Platforms: Windows: not planned, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.setTrafficLightPosition(position: { x: number; y: number } | null): void
```

## Behavior

- The coordinates are the close button’s origin in its AppKit title-bar container, in points from the left and bottom. The other two buttons follow at their native spacing.
- In a custom title bar, null restores automatic centering from its current height. A standard title bar restores the AppKit positions. The setting survives native fullscreen. Read the windowed position from appWindow.chrome.trafficLightPosition.
