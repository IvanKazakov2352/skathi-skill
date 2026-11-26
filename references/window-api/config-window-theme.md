# window.theme

> Sets the color scheme the app starts with.

Source: https://skathi.land/window-api/config-window-theme/

- Kind: Config option (Startup configuration)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "theme": "system" | "light" | "dark" } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `theme` (optional) | `string` | The starting value of `appWindow.theme`. Default: ``"system"``. |

## Behavior

- It is in place before the window is first shown, so a forced theme does not flash the OS one: on Windows the window's dark mode, on macOS the appearance of the window, its traffic lights and the panels AppKit opens.
- It applies to pop-outs as well.
- An unknown value prints an advisory and keeps `system`.
- Change it at run time with `appWindow.theme`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `system` | Supported | 0.2.0 | Follows the OS setting. |
| `light` | Partial | 0.2.0 | Forces light. On Linux, only `prefers-color-scheme` follows. |
| `dark` | Partial | 0.2.0 | Forces dark. On Linux, only `prefers-color-scheme` follows. |

## Examples

### A dark app with its own dark title bar

```ts
{
  "window": { "titleBarStyle": "hidden", "theme": "dark", "backdrop": "none" }
}
```

## Limitations

- On Linux, only `prefers-color-scheme` follows; nothing the OS draws changes.

## Related

- [appWindow.theme](theme.md)
- [window.backdrop](config-window-backdrop.md)
