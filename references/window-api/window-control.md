# --window-control

> Turns an element into the window's minimize, maximize or close button.

Source: https://skathi.land/window-api/window-control/

- Kind: Property (Title bar and chrome)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: supported since 0.2.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
--window-control: minimize | maximize | close | none;
```

## Behavior

- The host performs the action, so no click handler is needed. On Windows the OS performs it; on macOS and Linux the host does when the mouse button is released.
- In the main window, a `close` goes through `close-requested`, `beforeunload` and `pagehide`, as the OS close button does. In a pop-out, it closes the pop-out.
- A click dispatched from code, such as `el.click()` on the element or on a descendant, performs the action too.
- It follows `resizable`, `minimizable` and `maximizable`: with `false`, the matching button no longer acts.
- On macOS, the traffic lights are already the window's buttons; most apps draw none of their own there.
- See [--window-control](../css/window-control.md) in the CSS reference.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `minimize` | Supported | 0.2.0 | Minimizes the window. |
| `maximize` | Supported | 0.2.0 | Maximizes or restores the window. On Windows 11, hovering it opens the snap layouts flyout. |
| `close` | Supported | 0.2.0 | Closes the window as the user's close does. |
| `none` | Supported | 0.2.0 | Removes an earlier role. |

## Examples

### Custom caption buttons

```vue
<template>
  <div class="controls">
    <button class="min" aria-label="Minimize">–</button>
    <button class="max" aria-label="Maximize">□</button>
    <button class="close" aria-label="Close">✕</button>
  </div>
</template>

<style scoped>
.controls button {
  width: 46px;
  height: env(titlebar-area-height, 32px);
}
.min { --window-control: minimize; }
.max { --window-control: maximize; }
.close { --window-control: close; }
.close:hover { background-color: #c42b1c; }
</style>
```

## Edge cases

- Do not add a click handler that does the same: the window would act twice. `sk dev` warns about it.
- Under `titleBarStyle: "default"`, it does nothing, with an advisory.

## Related

- [app-region](app-region.md)
- [window.titleBarOverlay](config-window-title-bar-overlay.md)
- [close-requested](event-close-requested.md)
- [appWindow.isMaximized()](is-maximized.md)
