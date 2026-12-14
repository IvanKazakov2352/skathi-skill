# TrayMenuItem

> One entry of the tray menu: an action, a separator, a submenu, or the Quit item.

Source: https://skathi.land/app-api/tray-menu/

- Kind: Interface (Tray)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
type TrayMenuEntry = TrayMenuItem | false | null | undefined;

type TrayMenuItem =
  | { type: "separator" }
  | { label: string; disabled?: boolean; checked?: boolean; default?: boolean; onSelect?: () => void }
  | { label: string; disabled?: boolean; submenu: TrayMenuEntry[] }
  | { role: "quit"; label?: string; disabled?: boolean };
```

## Behavior

- `false`, `null` and `undefined` entries are skipped, so `cond && { … }` works inside the array.
- `checked: true` shows a check mark. Selecting the item does not toggle it; set the new state with another `set()`.
- `default: true` shows the item in bold on Windows, as the action a primary click would take. macOS ignores it.
- `disabled: true` greys the item out; its `onSelect` does not run.
- The `role: "quit"` item is labelled "Quit" unless `label` says otherwise. Selecting it quits the app as [`appWindow.close()`](../window-api/close.md) does: `pagehide` fires, `close-requested` does not.
- On Windows, `&` in a label is shown as is, not as a keyboard mnemonic.

## Examples

### A status submenu and a conditional item

```ts
import type { TrayMenuEntry } from "@skathi-native/runtime";
import { appTray } from "skathi:app";

type Status = "online" | "away" | "busy";

export function showTray(status: Status, setStatus: (s: Status) => void, update?: () => void): void {
  const choice = (s: Status, label: string) => ({ label, checked: status === s, onSelect: () => setStatus(s) });
  const menu: TrayMenuEntry[] = [
    { label: "Status", submenu: [choice("online", "Online"), choice("away", "Away"), choice("busy", "Do not disturb")] },
    update && { label: "Restart to update", onSelect: update },
    { type: "separator" },
    { role: "quit" },
  ];
  appTray.set({ menu });
}
```

## Edge cases

- A quit item cannot also have `onSelect`, `submenu` or `checked`, and a submenu cannot have `onSelect` or `checked`: either throws a `TypeError`.
- Labels must be non-empty, without NUL, and at most 512 UTF-16 code units. A `{ type: … }` other than `"separator"` throws.
- At most 512 items in the whole menu, nested at most 8 deep.
- On Windows, when the user signs out or shuts down, the quit path runs as if the Quit item had been selected.

## Limitations

- On Linux, `appTray.available` is `false` and `set(options)` throws an `Error` named `NotSupportedError`.

## Related

- [appTray.set()](tray-set.md)
- [appTray](app-tray.md)
