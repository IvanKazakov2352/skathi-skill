# --window-control

> Turns an element into a window button: `minimize`, `maximize` or `close`.

Source: https://skathi.land/css/window-control/

- Kind: Property (Interaction)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: supported since 0.2.0
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.

## Behavior

- On Windows, the OS performs the action. On macOS and Linux, the host performs it when the mouse button is released.
- In the main window, `close` dispatches `close-requested`, `beforeunload` and `pagehide`, as the OS close button does.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `minimize` | Supported | 0.2.0 |  |
| `maximize` | Supported | 0.2.0 |  |
| `close` | Supported | 0.2.0 |  |

## Examples

### Wire custom titlebar buttons to the window

The OS or the host performs the action, so the buttons need no click handlers; on Windows 11, hovering the `maximize` button opens the snap layouts flyout.

```css
.titlebar .ctl {
  width: 46px;
  height: 36px;
}
.titlebar .min {
  --window-control: minimize;
}
.titlebar .max {
  --window-control: maximize;
}
.titlebar .close {
  --window-control: close;
}
.titlebar .close:hover {
  background-color: #c42b1c;
}
```

## Edge cases

- Do not also attach a click handler that does the same: the window would act twice. `sk dev` warns about it.
- `el.click()` on the element or on one of its descendants performs the action, as a real press does.
- `--window-control: none` removes an earlier role but leaves the element in an ancestor's drag region; add `app-region: no-drag` to take it out.
- Declared in a state rule such as `:hover`, it applies whatever the state, with an advisory.
- With `titleBarStyle: "default"` the OS owns the caption buttons, and the property does nothing, with an advisory.

## Related

- [app-region](app-region.md)
