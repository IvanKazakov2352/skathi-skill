# raiseOnSecondInstance

> Brings the running app's window to the front when a second launch is forwarded to it.

Source: https://skathi.land/window-api/config-raise-on-second-instance/

- Kind: Config option (Startup configuration)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "raiseOnSecondInstance": boolean }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `raiseOnSecondInstance` (optional) | `boolean` | Top-level key of `sk.config.json`. Default: ``true``. |

## Behavior

- `SK_LAUNCH_RAISE=off` in the environment turns it off.

## Examples

### Keep a background app in the tray on a second launch

```ts
{
  "singleInstance": true,
  "raiseOnSecondInstance": false
}
```

## Limitations

- On Linux under Wayland, the compositor may only flag the window for attention instead of raising it.

## Related

- [singleInstance](config-single-instance.md)
- [appWindow.show()](show.md)
