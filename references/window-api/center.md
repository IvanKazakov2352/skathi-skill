# appWindow.center()

> Moves the main window to the center of the work area of its monitor.

Source: https://skathi.land/window-api/center/

- Kind: Method (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.center(): void
```

Returns: `undefined`.

## Behavior

- The outer rectangle, frame included, is centered within the work area of the monitor the window is on.

## Limitations

- On Linux under Wayland, it does nothing and prints an advisory: the compositor places the window.

## Related

- [appWindow.setBounds()](set-bounds.md)
- [window.screen](screen.md)
- [appWindow.getBounds()](get-bounds.md)
