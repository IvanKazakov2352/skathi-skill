# appWindow.visibleOnAllWorkspaces

> Requests that the window join every workspace.

Source: https://skathi.land/window-api/visible-on-all-workspaces/

- Kind: Property (Main window)
- Status in Skathi: Partial since 0.6.0
- Platforms: Windows: not planned, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.visibleOnAllWorkspaces: boolean
```

## Behavior

- When both alwaysOnTop and visibleOnAllWorkspaces are true, macOS hosts the existing content view in a nonactivating NSPanel. It floats on other apps’ fullscreen Spaces, can receive keyboard input and leaves the active app’s menu in place. Clearing either flag returns the content to its original window.
- Windows topmost applies to the current virtual desktop. On X11 the window manager handles the all-desktops request. Wayland delegates workspace membership to the compositor.
