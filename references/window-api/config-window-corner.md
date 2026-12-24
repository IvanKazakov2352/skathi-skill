# window.corner

> Sets the main window's corners when it opens.

Source: https://skathi.land/window-api/config-window-corner/

- Kind: Config option (Startup configuration)
- Status in Skathi: Partial since 0.15.0
- Platforms: Windows: partial, macOS: not planned, Linux: not planned
- New in 0.15: Arrived in 0.15.0.
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "corner": "system" | "none" | "small" | "round" | number } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `corner` (optional) | `"system" \| "none" \| "small" \| "round" \| number` | One of the system's corners by name, or a radius in CSS px. Default: ``"system"``. |

## Behavior

- Change it at run time with `appWindow.corner`, which describes the values.

## Limitations

- Windows 10, macOS and Linux keep the system's corners.
- A radius needs a `backdrop` of `transparent` or `none` and a hidden title bar.

## Related

- [appWindow.corner](corner.md)
- [<SkWindow corner>](sk-window-corner.md)
