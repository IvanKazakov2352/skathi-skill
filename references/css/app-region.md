# app-region

> Marks an element as a region that drags the window, as in an installed web app.

Source: https://skathi.land/css/app-region/

- Kind: Property (Interaction)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: supported since 0.2.0
- Experimental on the web.

## Behavior

- `app-region: drag` drags the window, as in an installed web app.
- `window-drag` is read as the same property.
- On Windows, the OS moves the window. On macOS and Linux, the host does, in the main window and in a popout with `chrome="hidden"`.
- A window drag region, as in Electron.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `drag` | Supported | 0.2.0 |  |
| `no-drag` | Supported | 0.2.0 |  |
| `move` | Supported | 0.2.0 | Same as `drag`. |
| `none` | Supported | 0.2.0 | Same as `no-drag`. |

## Examples

### Drag the window by a custom titlebar

The search field and the menu are carved out of the drag region, so they take clicks and focus.

```css
.titlebar {
  display: flex;
  align-items: center;
  height: 36px;
  app-region: drag;
  user-select: none;
}
.titlebar .search,
.titlebar .account-menu {
  app-region: no-drag;
}
```

## Edge cases

- It inherits: every descendant drags the window until one sets `app-region: no-drag` (or `none`).
- Unlike a browser or Electron, Skathi still delivers clicks inside a drag region. `sk dev` advises `no-drag` on any element there with a click or mouse listener, so the app behaves the same in a browser.
- An element with `--window-control` is never part of the drag region.
- With `titleBarStyle: "default"` the OS draws the caption, and `app-region` does nothing, with an advisory.

## Related

- [--window-control](window-control.md)
