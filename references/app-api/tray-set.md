# appTray.set()

> Shows, replaces or removes the tray icon, its tooltip, its menu and its click handler.

Source: https://skathi.land/app-api/tray-set/

- Kind: Method (Tray)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
appTray.set(options: TrayOptions | null): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `options.icon` (optional) | `string \| TrayPixels` | A packaged asset path, a `data:` URL, or RGBA pixels. Without it, the app's icon. See [TrayOptions.icon](tray-icon.md). |
| `options.tooltip` (optional) | `string` | Text on hover, at most 127 UTF-16 code units. On macOS an empty tooltip shows the app name. |
| `options.menu` (optional) | `TrayMenuEntry[]` | The menu. `false`, `null` and `undefined` entries are skipped. See [TrayMenuItem](tray-menu.md). |
| `options.onClick` (optional) | `() => void` | Runs on a primary click. Without it, a primary click opens the menu. |

Returns: `undefined`. `set(null)` removes the icon.

## Behavior

- Options are read and checked synchronously: an invalid model throws and the icon shown before stays as it was.
- The native update is queued, and several `set()` calls in a row show only the last.
- A primary click (left click, or Enter on the focused icon on Windows) runs `onClick`, or opens the menu when there is no `onClick`. A secondary click (right click; on macOS also Control-click) always opens the menu. With neither a menu nor `onClick`, a click does nothing.
- The icon decoded from a string is cached: calling `set()` again with the same string does not decode it again.

## Examples

### Show unread state in the tooltip

```ts
import { appTray, appWindow } from "skathi:app";

export function showUnread(count: number): void {
  if (!appTray.available) return;
  appTray.set({
    tooltip: count ? `${count} unread` : "No new messages",
    onClick: () => appWindow.show(),
    menu: [{ label: "Open", onSelect: () => appWindow.show() }, { role: "quit" }],
  });
}
```

## Edge cases

- `set(null)` on Linux does nothing and does not throw.
- Reading the options runs their getters and proxies once; a Vue `reactive()` model works.

## Limitations

- A `TypeError` names what is wrong: an option of the wrong type, an empty or over-long label, a tooltip over 127 UTF-16 units, more than 512 menu items, menus nested deeper than 8, or an icon that cannot be read.
- On Linux, `appTray.available` is `false` and `set(options)` throws an `Error` named `NotSupportedError`.

## Related

- [appTray](app-tray.md)
- [TrayOptions.icon](tray-icon.md)
- [TrayMenuItem](tray-menu.md)
