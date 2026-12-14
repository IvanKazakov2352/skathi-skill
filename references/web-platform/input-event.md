# InputEvent

> An event fired when editable content changes.

Source: https://skathi.land/web-platform/input-event/

- Kind: Interface (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/InputEvent
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/uievents.rs)

## Syntax

```ts
interface InputEvent extends UIEvent {
    readonly data: string | null;
    readonly inputType: string;
    readonly isComposing: boolean;
    getTargetRanges(): {
        readonly startContainer: null;
        readonly startOffset: number;
        readonly endContainer: null;
        readonly endOffset: number;
        readonly collapsed: boolean;
    }[];
}
new InputEvent(type: string, eventInitDict?: InputEventInit): InputEvent
```

## Examples

### Accept only digits in a code field

Cancelling `beforeinput` stops the edit, so no `input` event follows.

```vue
<script setup lang="ts">
import { ref } from "vue";

const code = ref("");

function onBeforeInput(e: InputEvent) {
  if (e.data && /\D/.test(e.data)) e.preventDefault();
}
</script>

<template>
  <input v-model="code" maxlength="6" @beforeinput="onBeforeInput" />
</template>
```

### Skip autosave for undo and redo

```ts
export function onEditorInput(e: InputEvent, autosave: () => void) {
  if (e.inputType === "historyUndo" || e.inputType === "historyRedo") return;
  autosave();
}
```

## Edge cases

- Typing fires `keydown`, `beforeinput`, the edit, then `input`, each with `inputType: "insertText"` and the character in `data`.
- Enter and Shift+Enter in a `<textarea>` are `insertLineBreak` with `data` `null`; Backspace, Ctrl+Backspace and Delete are deletion types with no `data`, and with nothing to delete no event fires.
- Paste and cut fire after their clipboard event, as `insertFromPaste` with the text and `deleteByCut`.
- During an IME composition, `beforeinput` cannot be cancelled, and `v-model` leaves the model alone until the composition ends.

## Types

### InputEventInit

```ts
interface InputEventInit extends UIEventInit {
    data?: string | null;
    inputType?: string;
    isComposing?: boolean;
}
```

## Related

- [Event](event.md)
- [CustomEvent](custom-event.md)
- [EventTarget](event-target.md)
- [UIEvent](ui-event.md)
- [MouseEvent](mouse-event.md)
- [PointerEvent](pointer-event.md)
- [KeyboardEvent](keyboard-event.md)
- [WheelEvent](wheel-event.md)
- [GestureEvent](gesture-event.md)
- [FocusEvent](focus-event.md)
- [DragEvent](drag-event.md)
