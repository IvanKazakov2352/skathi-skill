# KeyboardEvent

> An event from a key press or release.

Source: https://skathi.land/web-platform/keyboard-event/

- Kind: Interface (DOM and events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/KeyboardEvent
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/uievents.rs)

## Syntax

```ts
interface KeyboardEvent extends UIEvent {
    readonly ctrlKey: boolean;
    readonly shiftKey: boolean;
    readonly altKey: boolean;
    readonly metaKey: boolean;
    readonly key: string;
    readonly code: string;
    readonly location: number;
    readonly repeat: boolean;
    readonly isComposing: boolean;
    getModifierState(keyArg: string): boolean;
}
new KeyboardEvent(type: string, eventInitDict?: KeyboardEventInit): KeyboardEvent
```

## Examples

### Save with Ctrl+S, ⌘S on a Mac

`e.code` names the physical key, so the shortcut also works on a Cyrillic or AZERTY layout, where `e.key` is another letter. For app shortcuts, [`defineKeymap`](../guides/recipes/keyboard-shortcuts.md) with `"Mod"` does this for you and draws the hint with `SkKbd`.

```ts
import { os } from "skathi:os";

export function bindSaveShortcut(save: () => void) {
  const onKey = (e: KeyboardEvent) => {
    const mod = os.platform === "darwin" ? e.metaKey : e.ctrlKey;
    if (mod && e.code === "KeyS") {
      e.preventDefault();
      save();
    }
  };
  document.addEventListener("keydown", onKey);
  return () => document.removeEventListener("keydown", onKey);
}
```

### Close a dialog with Escape

```vue
<script setup lang="ts">
const emit = defineEmits<{ close: [] }>();
</script>

<template>
  <div class="dialog" tabindex="-1" @keydown.esc.stop="emit('close')">
    <slot />
  </div>
</template>
```

## Edge cases

- Enter on a `<button>` clicks it on the press, before `keyup`; Space clicks it on the release, after the `keyup` listeners. Cancelling that `keydown` or `keyup` clicks nothing.
- The Menu key arrives as `key: "ContextMenu"`, and its `contextmenu` event follows the `keyup`.
- A `keydown` handler cannot force layout: after a DOM change in the same handler, sizes and `scrollHeight` are a frame old. Read them in `requestAnimationFrame`.

## Limitations

- Desktop keydown and keyup report the layout's `key`, the physical `code`, and the held modifier flags. `location` distinguishes left (1), right (2), and keypad (3) keys. Other keys use 0. Held keydown events set `repeat`.
- Legacy `keyCode` and `charCode` are unavailable.

## Types

### KeyboardEventInit

```ts
interface KeyboardEventInit extends UIEventInit, EventModifierInit {
    key?: string;
    code?: string;
    location?: number;
    repeat?: boolean;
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
- [WheelEvent](wheel-event.md)
- [GestureEvent](gesture-event.md)
- [FocusEvent](focus-event.md)
- [InputEvent](input-event.md)
- [DragEvent](drag-event.md)
