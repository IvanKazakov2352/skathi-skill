# window.minimizable

> Sets whether the main window has a minimize button.

Source: https://skathi.land/window-api/config-window-minimizable/

- Kind: Config option (Startup configuration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.2.0, Linux: supported since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "minimizable": boolean } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `minimizable` (optional) | `boolean` | `false` removes minimize. Default: ``true``. |

## Behavior

- It is read once when the window opens; a change needs a restart.
- A `--window-control: minimize` area then does nothing. `appWindow.minimize()` still works.

## Examples

### A setup wizard that cannot be minimized

```ts
{
  "window": { "title": "Setup", "minimizable": false, "resizable": false }
}
```

## Related

- [window.resizable](config-window-resizable.md)
- [appWindow.minimize()](minimize.md)
