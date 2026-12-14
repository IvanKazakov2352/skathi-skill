# HotkeyChord

> The buttons of a hotkey: keyboard keys as Windows virtual-key codes or scan codes, and mouse buttons, on every platform.

Source: https://skathi.land/app-api/hotkeys-chord/

- Kind: Interface (Global hotkeys)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
interface HotkeyChord {
  readonly buttons: readonly HotkeyButton[];
}

interface HotkeyButton {
  readonly device: number; // 0 keyboard, 1 mouse
  readonly code: number;
}
```

## Behavior

- Keyboard (`device: 0`): a Windows virtual-key code from 1 to 255 (`0x41` is A, `0x70` is F1, `0xa2` is left Ctrl, `0x5b` is the left Windows or Cmd key), or `0x10000 | scanCode` for a key that no virtual-key code tells apart.
- Mouse (`device: 1`): 1 left, 2 right, 3 middle, 4 and 5 the side buttons.
- On macOS, key codes are translated to the same virtual-key codes, so a chord stored as JSON moves between platforms.
- `captureOnce()` returns a chord in this shape; store it and pass it back in a binding.

## Examples

### Show a chord to the user

```ts
import type { HotkeyChord } from "@skathi-native/runtime";

const names: Record<number, string> = { 0xa0: "Shift", 0xa1: "Right Shift", 0xa2: "Ctrl", 0xa3: "Right Ctrl", 0xa4: "Alt", 0xa5: "Right Alt", 0x5b: "Win", 0x20: "Space" };
const mouse = ["", "Left button", "Right button", "Middle button", "Back", "Forward"];

export function describe(chord: HotkeyChord): string {
  return chord.buttons
    .map(({ device, code }) => {
      if (device === 1) return mouse[code] ?? `Mouse ${code}`;
      if (code >= 0x70 && code <= 0x87) return `F${code - 0x6f}`;
      if ((code >= 0x30 && code <= 0x39) || (code >= 0x41 && code <= 0x5a)) return String.fromCharCode(code);
      return names[code] ?? `Key ${code.toString(16)}`;
    })
    .join(" + ");
}
```

## Edge cases

- A device other than 0 or 1, a keyboard code of 0 or above 255 that is not a scan code, or a mouse code outside 1 to 5 throws a `TypeError` in `setBindings()`.

## Related

- [appHotkeys.setBindings()](hotkeys-set-bindings.md)
- [appHotkeys.captureOnce()](hotkeys-capture-once.md)
