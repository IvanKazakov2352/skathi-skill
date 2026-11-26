# appTray

> Puts an icon with a menu in the system tray or the macOS menu bar.

Source: https://skathi.land/window-api/app-tray/

- Kind: Property (Taskbar and dock)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
import { appTray } from "skathi:app";

appTray.available: boolean
appTray.set(options: TrayOptions | null): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `options.icon` (optional) | `string \| TrayPixels` | An asset path, a data URL, or RGBA pixels. |
| `options.tooltip` (optional) | `string` | Text shown on hover. |
| `options.menu` (optional) | `TrayMenuEntry[]` | Items with `label` and `onSelect`, `{ type: "separator" }`, submenus, and `{ role: "quit" }`. |
| `options.onClick` (optional) | `() => void` | Runs on a primary click. Without it, the click opens the menu. |

Returns: `set()` returns `undefined`. `null` removes the icon.

## Behavior

- `set()` replaces the whole tray model each time.
- A `role: "quit"` item quits the app as `appWindow.close()` does: `pagehide` fires, `close-requested` does not.
- A window started hidden with no tray icon is shown after 10 s, so the app cannot become unreachable.
- Every option, the icon formats and the menu items are in the [App APIs reference](../app-api/app-tray.md).

## Examples

### A tray icon that reopens the window

```ts
import { appTray, appWindow } from "skathi:app";

if (appTray.available) {
  appTray.set({
    icon: "assets/tray.png",
    tooltip: "Sync is running",
    onClick: () => appWindow.show(),
    menu: [
      { label: "Open", onSelect: () => appWindow.show() },
      { type: "separator" },
      { role: "quit", label: "Quit Sync" },
    ],
  });
}
```

## Edge cases

- An asset path such as `"assets/tray.png"` is read from the packaged app; under `sk dev` it throws a `TypeError`. Use a `data:` URL or pixels there.

## Limitations

- On Linux, `available` is `false` and `set()` throws `NotSupportedError`.

## Related

- [appWindow.show()](show.md)
- [appWindow.hide()](hide.md)
- [close-requested](event-close-requested.md)
