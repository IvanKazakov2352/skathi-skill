# <SkWindow> focus()

> Asks the OS to activate an already visible, focusable pop-out, or only to bring it to the front.

Source: https://skathi.land/window-api/sk-window-focus/

- Kind: Exposed member (Pop-out windows)
- Status in Skathi: Partial since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
focus(options?: { keyboard?: boolean }): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `keyboard` (optional) | `boolean` | `false` brings the pop-out to the front of its level without activating the app; the keyboard stays with the window or app that has it. Works on a `focusable={false}` pop-out too. Default: ``true``. |

## Behavior

- The compositor may decline activation. The pop-out keeps its current visibility.
- On Linux, `keyboard: false` leaves the pop-out where it is.
