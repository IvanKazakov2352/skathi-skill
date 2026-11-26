# window.focus

> Lets `window.focus()` raise the main window instead of only asking for attention.

Source: https://skathi.land/window-api/config-window-focus/

- Kind: Config option (Startup configuration)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "focus": "raise" } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `focus` (optional) | `"raise"` | The only accepted value. |

## Behavior

- `SK_WINDOW_FOCUS=raise` in the environment does the same.
- Any other value is ignored without a warning.
- It does not decide whether the window comes to the front when the app starts.

## Examples

### Let a timer app jump to the front when time is up

Then `window.focus()` in the app activates and raises the window.

```ts
{
  "window": { "focus": "raise" }
}
```

## Limitations

- On Linux under Wayland, the compositor may refuse to raise the window.

## Related

- [window.focus()](window-focus.md)
- [appWindow.show()](show.md)
