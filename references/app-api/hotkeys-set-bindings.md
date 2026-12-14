# appHotkeys.setBindings()

> Replaces every global hotkey binding at once, and starts the system hooks on the first call.

Source: https://skathi.land/app-api/hotkeys-set-bindings/

- Kind: Method (Global hotkeys)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
appHotkeys.setBindings(bindings: readonly HotkeyBinding[]): boolean

interface HotkeyBinding {
  readonly id: string;
  readonly chord: HotkeyChord;
  readonly suppress?: boolean;
  readonly triggerCooldownMs?: number;
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `id` | `string` | Unique, not empty, at most 128 bytes. `onFired` reports it. |
| `chord` | `HotkeyChord` | Up to 16 buttons that must all be held. See [HotkeyChord](hotkeys-chord.md). |
| `suppress` (optional) | `boolean` | Swallow the key presses that complete the chord, so the focused app never sees them. Default: `false`. |
| `triggerCooldownMs` (optional) | `number` | The shortest time between two `down` edges of this binding, at most 60000. Default: `0`. |

Returns: `true` when the bindings changed, `false` when they equal the current ones.

## Behavior

- A chord fires when its last button goes down while the others are held, in any order. Holding a key that is not in the chord does not block it, but holding an extra modifier (Shift, Ctrl, Alt, Win or Cmd) does: Ctrl+K does not fire on Ctrl+Shift+K.
- When several bindings match one press, the one with the most buttons wins; equal sizes all fire.
- Key repeat does not fire again: a binding fires once per press.
- A changed set releases what was held first: a `down` already delivered gets its `up` right away, inside the call.
- A binding with an empty `buttons` list is ignored. Buttons listed twice count once.
- A Vue `reactive()` or `ref()` array works as `bindings`.

## Examples

### Bindings the user edits in settings

The first binding is left Ctrl+Shift+M; the second is the mouse's back side button, swallowed so the browser in front does not navigate back.

```vue
<script setup lang="ts">
import { ref, watch } from "vue";
import type { HotkeyBinding } from "@skathi-native/runtime";
import { appHotkeys } from "skathi:app";

const CTRL = 0xa2;
const SHIFT = 0xa0;
const bindings = ref<HotkeyBinding[]>([
  { id: "mute", chord: { buttons: [{ device: 0, code: CTRL }, { device: 0, code: SHIFT }, { device: 0, code: 0x4d }] } },
  { id: "ptt", chord: { buttons: [{ device: 1, code: 4 }] }, suppress: true },
]);

watch(bindings, (next) => appHotkeys.setBindings(next), { deep: true, immediate: true });
</script>

<template>
  <p v-if="!appHotkeys.available">Global shortcuts are not available on this system.</p>
</template>
```

## Edge cases

- `0x10`, `0x11` and `0x12` (Shift, Ctrl, Alt without a side) mean the left key. Bind `0xa1`, `0xa3` or `0xa5` for the right one.
- `suppress` swallows only the presses that complete the chord, and their releases; the other keys of the chord still reach the focused app.
- Calling it on Linux returns normally and binds nothing.

## Limitations

- It throws a `TypeError` for a list that is not an array, more than 128 bindings, a duplicate or empty `id`, an unknown field in a binding, more than 16 buttons, a cooldown over 60000, or a button code outside the ranges in [HotkeyChord](hotkeys-chord.md).
- On macOS, the hooks need Accessibility access. Without it they do not start, and `status().error` says where to grant it; call `restart()` once it is granted.
- On Linux, `available` is `false`: the hooks cannot start, `status().error` says so, and `captureOnce()` rejects with "hotkeys are not running".

## Related

- [HotkeyChord](hotkeys-chord.md)
- [appHotkeys.onFired()](hotkeys-on-fired.md)
- [appHotkeys.captureOnce()](hotkeys-capture-once.md)
- [appHotkeys](app-hotkeys.md)
