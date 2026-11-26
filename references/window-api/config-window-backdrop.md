# window.backdrop

> Sets the material behind the main window's transparent content when the app starts.

Source: https://skathi.land/window-api/config-window-backdrop/

- Kind: Config option (Startup configuration)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "backdrop": "mica" | "mica-alt" | "tabbed" | "acrylic" | "blur" | "transparent" | "none" | "opaque" } }
```

## Behavior

- On Windows before build 22621, `mica` and `mica-alt` become `acrylic`, with an advisory.
- An unknown value prints an advisory and keeps `mica`.
- It is also the default backdrop of every `<SkWindow>`, even after the app changes `appWindow.backdrop`.
- Change it at run time with `appWindow.backdrop`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `mica` | Supported | 0.2.0 | The default. |
| `mica-alt` | Supported | 0.2.0 | `tabbed` is a synonym. |
| `acrylic` | Supported | 0.2.0 | `blur` is a synonym. |
| `transparent` | Partial | 0.2.0 | On Linux it depends on the compositor. |
| `none` | Supported | 0.2.0 | `opaque` is a synonym. |

## Examples

### A blurred, translucent launcher

```ts
{
  "window": { "width": 640, "height": 72, "backdrop": "acrylic", "resizable": false }
}
```

## Limitations

- On macOS, the three materials draw the same behind-window blur.
- On Linux, the three materials draw an opaque fill.

## Related

- [appWindow.backdrop](backdrop.md)
- [<SkWindow backdrop>](sk-window-backdrop.md)
