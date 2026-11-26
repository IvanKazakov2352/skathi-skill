# window.opacity

> Sets native window opacity before the main window is shown.

Source: https://skathi.land/window-api/config-window-opacity/

- Kind: Config option (Startup configuration)
- Status in Skathi: Partial since 0.6.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "opacity": 0.85 } }
```

## Related

- [appWindow.opacity](opacity.md)
- [appWindow.show()](show.md)
- [appWindow.hide()](hide.md)
