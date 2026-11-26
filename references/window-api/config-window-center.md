# window.center

> Opens the main window centred on its monitor's work area.

Source: https://skathi.land/window-api/config-window-center/

- Kind: Config option (Startup configuration)
- Status in Skathi: Partial since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "center": boolean } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `center` (optional) | `boolean` | `true` centres the window, whatever `x` and `y` say. Default: ``false``. |

## Behavior

- It is read once when the window opens; a change needs a restart.
- Without `x` and `y` the window is centred anyway; `center: true` says so explicitly.
- With `x` or `y` as well, the window is centred, the host prints an advisory and `sk build` warns.

## Examples

### Centre the window on the monitor under the pointer

```ts
{
  "window": { "center": true, "monitor": "cursor" }
}
```

## Limitations

- On Linux under Wayland, the compositor places the window.

## Related

- [window.x](config-window-x.md)
- [window.monitor](config-window-monitor.md)
- [appWindow.center()](center.md)
