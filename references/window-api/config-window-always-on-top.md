# window.alwaysOnTop

> Starts the main window above other windows.

Source: https://skathi.land/window-api/config-window-always-on-top/

- Kind: Config option (Startup configuration)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "alwaysOnTop": boolean } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `alwaysOnTop` (optional) | `boolean` | Whether the window starts topmost. Default: ``false``. |

## Behavior

- Change it at run time with `appWindow.alwaysOnTop`.

## Examples

### A small timer that floats above everything

```ts
{
  "window": { "title": "Timer", "width": 240, "height": 120, "alwaysOnTop": true }
}
```

## Limitations

- On Linux under Wayland, it prints an advisory and does nothing.

## Related

- [appWindow.alwaysOnTop](always-on-top.md)
