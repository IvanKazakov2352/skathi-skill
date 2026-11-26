# appWindow.isVisible()

> Returns whether the main window is shown, as opposed to hidden with `hide()`.

Source: https://skathi.land/window-api/is-visible/

- Kind: Method (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.isVisible(): boolean
```

Returns: `true` when the window is shown. A minimized window counts as shown.

## Behavior

- It re-reads the window first, so it is exact right after a verb in the same handler.
- It is reactive.

## Examples

### Play a sound only while the window is hidden

```ts
import { appWindow } from "skathi:app";

export function onMessage(chime: HTMLAudioElement) {
  if (!appWindow.isVisible()) void chime.play();
}
```

## Edge cases

- On Windows, it returns `true` while the window waits for its first frame before being shown.

## Limitations

- On Linux under Wayland, it always returns `true`.

## Related

- [appWindow.hide()](hide.md)
- [appWindow.show()](show.md)
- [document.visibilityState / hidden](document-visibility-state.md)
- [appWindow.isMinimized()](is-minimized.md)
