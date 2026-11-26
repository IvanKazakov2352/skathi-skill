# window.maximizable

> Sets whether the user can maximize the main window.

Source: https://skathi.land/window-api/config-window-maximizable/

- Kind: Config option (Startup configuration)
- Status in Skathi: Supported since 0.3.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "maximizable": boolean } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `maximizable` (optional) | `boolean` | `false` removes maximize. Default: ``true``. |

## Behavior

- It is read once when the window opens; a change needs a restart.
- With `false`, the maximize button, a double-click on a drag area and a `--window-control: maximize` area no longer maximize the window.
- On macOS, the zoom button is disabled.
- `resizable: false` removes maximize as well.

## Examples

### A preferences window that cannot be maximized

```ts
{
  "window": { "title": "Preferences", "maximizable": false }
}
```

## Related

- [window.resizable](config-window-resizable.md)
- [window.minimizable](config-window-minimizable.md)
- [appWindow.maximize()](maximize.md)
