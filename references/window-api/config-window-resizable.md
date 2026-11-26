# window.resizable

> Sets whether the user can resize the main window.

Source: https://skathi.land/window-api/config-window-resizable/

- Kind: Config option (Startup configuration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.2.0, Linux: supported since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "resizable": boolean } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `resizable` (optional) | `boolean` | `false` removes the resize edges. Default: ``true``. |

## Behavior

- It is read once when the window opens; a change needs a restart.
- `false` also removes maximize. On Windows, the maximize button area then acts as caption, and no snap layouts flyout appears.
- On Linux, `false` also fixes the size for code: `setBounds()` and `resizeTo()` cannot change it.

## Examples

### A fixed-size calculator

```ts
{
  "window": { "width": 320, "height": 480, "resizable": false }
}
```

## Related

- [window.minimizable](config-window-minimizable.md)
- [window.maximizable](config-window-maximizable.md)
- [<SkWindow resizable>](sk-window-resizable.md)
