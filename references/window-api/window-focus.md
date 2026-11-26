# window.focus()

> Asks for the user's attention, or raises the main window when the app opts in.

Source: https://skathi.land/window-api/window-focus/

- Kind: Function (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/Window/focus

## Syntax

```ts
window.focus(): void
```

Returns: `undefined`.

## Behavior

- By default it does not raise the window: it flashes the taskbar button or bounces the Dock icon, and prints an advisory once.
- With `"focus": "raise"` in the `window` block of `sk.config.json`, it activates and raises the window.
- To always raise, call `appWindow.show()`.

## Examples

### Flag the window when a build fails

```ts
export function onBuildResult(ok: boolean) {
  if (!ok && !document.hasFocus()) window.focus();
}
```

## Limitations

- On macOS, it bounces the Dock icon only when the app is not already active.
- On Linux under Wayland, the attention request does nothing. Under X11 it sets the urgency hint.

## Related

- [window.focus](config-window-focus.md)
- [appWindow.show()](show.md)
- [document.hasFocus()](document-has-focus.md)
