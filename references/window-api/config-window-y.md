# window.y

> Places the main window when it is created: CSS px from the top edge of its monitor's work area.

Source: https://skathi.land/window-api/config-window-y/

- Kind: Config option (Startup configuration)
- Status in Skathi: Partial since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "y": number } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `y` (optional) | `number` | CSS px from the top edge of the work area to the window. Default: `centred`. |

## Behavior

- It is read once when the window opens; a change needs a restart.
- Without it the window is centred vertically. It works as `window.x` does, on the other axis.
- Under `titleBarStyle: "default"`, it places the top of the OS caption, which stays inside the work area.

## Examples

### Open at the top of the screen, centred horizontally

```ts
{
  "window": { "y": 0 }
}
```

## Limitations

- On Linux under Wayland, the compositor places the window and `y` is ignored.

## Related

- [window.x](config-window-x.md)
- [window.monitor](config-window-monitor.md)
- [appWindow.setBounds()](set-bounds.md)
