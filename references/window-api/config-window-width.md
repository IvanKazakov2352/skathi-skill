# window.width

> Sets the main window's width when it opens, in CSS px.

Source: https://skathi.land/window-api/config-window-width/

- Kind: Config option (Startup configuration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "width": number } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `width` (optional) | `number > 0` | Initial width in CSS px. Default: ``640``. |

## Behavior

- It is read once when the window opens; a change needs a restart.
- `SK_WINDOW=WxH` in the environment overrides it.

## Examples

### Open a wide editor window

```ts
{
  "window": { "width": 1280, "height": 800 }
}
```

## Related

- [window.height](config-window-height.md)
- [window.minWidth](config-window-min-width.md)
- [appWindow.setContentBounds()](set-content-bounds.md)
