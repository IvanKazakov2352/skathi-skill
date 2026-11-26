# getCurrentWindow()

> Returns `appWindow`, so code written for Tauri's `getCurrentWindow()` runs unchanged.

Source: https://skathi.land/window-api/get-current-window/

- Kind: Function (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
import { getCurrentWindow } from "@skathi-native/runtime";

getCurrentWindow(): SkAppWindow
```

Returns: `appWindow`, the main window.

## Behavior

- It returns the main window also when called from code inside a pop-out.

## Examples

### Port a Tauri title bar helper

`--window-control` on the buttons gives the native behavior instead, including the snap layouts flyout on Windows.

```ts
import { getCurrentWindow } from "@skathi-native/runtime";

export function wireTitlebar(min: HTMLElement, max: HTMLElement, close: HTMLElement) {
  const win = getCurrentWindow();
  min.addEventListener("click", () => win.minimize());
  max.addEventListener("click", () => win.toggleMaximize());
  close.addEventListener("click", () => win.close());
}
```

## Related

- [appWindow](app-window.md)
- [<SkWindow>](sk-window.md)
