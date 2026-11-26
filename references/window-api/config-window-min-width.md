# window.minWidth

> Sets the narrowest the user can make the main window, in CSS px.

Source: https://skathi.land/window-api/config-window-min-width/

- Kind: Config option (Startup configuration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "minWidth": number } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `minWidth` (optional) | `number >= 0` | Minimum width in CSS px. |

## Behavior

- It is read once when the window opens; a change needs a restart.
- It sets the initial width. setMinSize() changes or clears the limit at runtime.
- On Windows, a value above 500 prints an advisory: the Windows 11 snap layouts reject such a window.

## Examples

### Keep a two-pane layout from collapsing

```ts
{
  "window": { "minWidth": 480, "minHeight": 320 }
}
```

## Edge cases

- Use appWindow.setMaxSize() for a live maximum.

## Related

- [window.minHeight](config-window-min-height.md)
- [<SkWindow minWidth>](sk-window-min-width.md)
