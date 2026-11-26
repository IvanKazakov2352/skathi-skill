# window.height

> Sets the main window's height when it opens, in CSS px.

Source: https://skathi.land/window-api/config-window-height/

- Kind: Config option (Startup configuration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "height": number } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `height` (optional) | `number > 0` | Initial height in CSS px. Default: ``420``. |

## Behavior

- It is read once when the window opens; a change needs a restart.
- `SK_WINDOW=WxH` in the environment overrides it.

## Examples

### A tall, narrow chat window

```ts
{
  "window": { "width": 420, "height": 760 }
}
```

## Related

- [window.width](config-window-width.md)
- [window.minHeight](config-window-min-height.md)
