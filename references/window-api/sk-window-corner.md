# <SkWindow corner>

> Sets the Windows 11 corner preference for the window frame.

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

- Use system (default), none, small or round. DWM selects the radius. Monitor-cover windows keep square corners.
