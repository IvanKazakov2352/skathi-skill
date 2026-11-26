# appWindow.minimize()

> Minimizes the main window to the taskbar or the Dock.

Source: https://skathi.land/window-api/minimize/

- Kind: Method (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.minimize(): void
```

Returns: `undefined`.

## Behavior

- `visibilitychange` (to hidden) and then `minimize` fire in the same frame. Restoring fires `visibilitychange` (to visible) and then `restore`.
- Calling it on a minimized window does nothing.
- It works when `window.minimizable` is `false` in `sk.config.json`.

## Examples

### Get out of the way while a long export runs

```ts
import { appWindow } from "skathi:app";

export async function exportAndMinimize(run: () => Promise<void>) {
  appWindow.minimize();
  await run();
  appWindow.restore();
}
```

## Limitations

- On Linux under Wayland, the compositor may refuse it. When it minimizes, `isMinimized()` stays `false` and no `minimize`, `restore` or `visibilitychange` event fires.

## Related

- [appWindow.isMinimized()](is-minimized.md)
- [appWindow.restore()](restore.md)
- [minimize](event-minimize.md)
- [restore](event-restore.md)
