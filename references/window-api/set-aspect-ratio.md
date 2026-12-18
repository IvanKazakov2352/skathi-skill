# appWindow.setAspectRatio()

> Locks the width-to-height ratio of the native client area.

Source: https://skathi.land/window-api/set-aspect-ratio/

- Kind: Method (Main window)
- Status in Skathi: Supported since 0.6.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.setAspectRatio(ratio: number | null): void
```

## Behavior

- Use 16 / 9 for a widescreen player. A width in setBounds or setContentBounds drives the height. A height-only request drives the width. The native window frame and caption are accounted for separately.
- The constraint applies during live resize on Windows and macOS and during interactive xdg-shell resize on Wayland. Fullscreen and full maximization use the compositor’s dimensions. Pass null to release the lock.
- On Windows, vertical maximize and Snap layouts also respect the ratio. When you drag an edge, extra growth to preserve the ratio stops at the work area unless the window or the pointer already extends beyond it.
