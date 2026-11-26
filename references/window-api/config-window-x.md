# window.x

> Places the main window when it is created: CSS px from the left edge of its monitor's work area.

Source: https://skathi.land/window-api/config-window-x/

- Kind: Config option (Startup configuration)
- Status in Skathi: Partial since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "x": number } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `x` (optional) | `number` | CSS px from the left edge of the work area to the window. Default: `centred`. |

## Behavior

- It is read once when the window opens; a change needs a restart.
- The window is created at that place, so it never shows at a default one first.
- The work area is the monitor minus the taskbar or the Dock. `window.monitor` picks the monitor; the default is the primary one.
- Without it the window is centred horizontally: `{ "y": 0 }` opens at the top, centred.
- The window is kept inside the work area. A value past an edge puts the window against that edge, and a window larger than the work area is shrunk to fit it. Under `titleBarStyle: "default"` the OS caption stays on screen too.
- On Windows, the number is in the target monitor's own scale.
- With `center: true` as well, the window is centred and `sk build` warns.

## Examples

### Open a narrow side window at the top-left of the screen

```ts
{
  "window": { "width": 380, "height": 720, "x": 16, "y": 16 }
}
```

## Limitations

- On Linux under Wayland, the compositor places the window and `x` is ignored.

## Related

- [window.y](config-window-y.md)
- [window.monitor](config-window-monitor.md)
- [window.center](config-window-center.md)
- [appWindow.setBounds()](set-bounds.md)
