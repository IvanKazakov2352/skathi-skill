# window.visibleOnAllWorkspaces

> Sets initial workspace membership for the main window.

Source: https://skathi.land/window-api/config-window-visible-on-all-workspaces/

- Kind: Config option (Startup configuration)
- Status in Skathi: Partial since 0.6.0
- Platforms: Windows: not planned, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "alwaysOnTop": true, "visibleOnAllWorkspaces": true } }
```

## Related

- [appWindow.visibleOnAllWorkspaces](visible-on-all-workspaces.md)
- [appWindow.alwaysOnTop](always-on-top.md)
