# window.minHeight

> Sets the shortest the user can make the main window, in CSS px.

Source: https://skathi.land/window-api/config-window-min-height/

- Kind: Config option (Startup configuration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "minHeight": number } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `minHeight` (optional) | `number >= 0` | Minimum height in CSS px. |

## Behavior

- It sets the initial minimum height. setMinSize() changes or clears the limit at runtime.

## Examples

### Leave room for a toolbar and a status bar

```ts
{
  "window": { "minWidth": 360, "minHeight": 240 }
}
```

## Related

- [window.minWidth](config-window-min-width.md)
- [<SkWindow minHeight>](sk-window-min-height.md)
