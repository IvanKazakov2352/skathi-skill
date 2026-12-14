# appHotkeys.captureOnce()

> Records the next chord the user presses anywhere on the system, for a "press a shortcut" field.

Source: https://skathi.land/app-api/hotkeys-capture-once/

- Kind: Method (Global hotkeys)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
appHotkeys.captureOnce(): Promise<HotkeyChord>
```

Returns: A promise for the chord, settled when every key of it has been released.

## Behavior

- Every key or button pressed counts, in the order first pressed, up to 16; the chord is complete when all of them are up again. Modifiers already held when the capture starts are part of it.
- Keys pressed during a capture are swallowed: the focused app does not see them, and no binding fires. A `down` already delivered gets its `up` when the capture starts.
- The left and right mouse buttons are not recorded, so the user can still click; the middle and side buttons are.
- Esc cancels. After 10 s the capture ends: with what was pressed so far, or rejected when nothing was.
- It starts the hooks if they are not running.

## Examples

### A shortcut field

```vue
<script setup lang="ts">
import { ref } from "vue";
import type { HotkeyChord } from "@skathi-native/runtime";
import { appHotkeys } from "skathi:app";

const emit = defineEmits<{ change: [chord: HotkeyChord] }>();
const recording = ref(false);
const message = ref("");

async function record() {
  recording.value = true;
  message.value = "Press the shortcut, Esc to cancel";
  try {
    emit("change", await appHotkeys.captureOnce());
    message.value = "";
  } catch (error) {
    message.value = String(error).includes("timeout") ? "Nothing was pressed" : "";
  } finally {
    recording.value = false;
  }
}
</script>

<template>
  <button :disabled="recording" @click="record">{{ recording ? "Listening…" : "Set shortcut" }}</button>
  <button v-if="recording" @click="appHotkeys.cancelCapture()">Cancel</button>
  <small>{{ message }}</small>
</template>
```

## Edge cases

- It rejects with an `Error` whose message is "hotkey capture cancelled" (Esc, `cancelCapture()` or a reload), "hotkey capture timeout" (10 s and nothing pressed) or "hotkey capture superseded" (another `captureOnce()` started).
- Where the hooks cannot run it rejects with "hotkeys are not running".

## Limitations

- On macOS, the hooks need Accessibility access. Without it they do not start, and `status().error` says where to grant it; call `restart()` once it is granted.
- On Linux, `available` is `false`: the hooks cannot start, `status().error` says so, and `captureOnce()` rejects with "hotkeys are not running".

## Related

- [appHotkeys.cancelCapture()](hotkeys-cancel-capture.md)
- [HotkeyChord](hotkeys-chord.md)
- [appHotkeys.setBindings()](hotkeys-set-bindings.md)
