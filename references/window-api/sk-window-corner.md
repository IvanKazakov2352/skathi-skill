# <SkWindow corner>

> Sets the pop-out's corners on Windows 11: one of the system's by name, or a radius in CSS px.

Source: https://skathi.land/window-api/sk-window-corner/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Partial since 0.11.0
- Platforms: Windows: partial, macOS: not planned, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow corner="small" />
```

## Behavior

- Use system (default), none, small or round, and DWM selects the radius. Monitor-cover windows keep square corners.
- A number, as in `:corner="20"`, cuts the window to that radius, as `appWindow.corner` does. It needs `chrome="hidden"` and a `backdrop` of `transparent` or `none`; without them the pop-out keeps the system's round corner.

## Related

- [appWindow.corner](corner.md)
