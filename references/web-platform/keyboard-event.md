# KeyboardEvent

> An event from a key press or release.

Source: https://skathi.land/web-platform/keyboard-event/

- Kind: Interface (DOM and events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/KeyboardEvent

## Examples

### Save with Ctrl+S

```ts
export function bindSaveShortcut(save: () => void) {
  const onKey = (e: KeyboardEvent) => {
    if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === "s") {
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
