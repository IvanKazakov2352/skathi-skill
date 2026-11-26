# FocusEvent

> An event fired when an element gains or loses focus.

Source: https://skathi.land/web-platform/focus-event/

- Kind: Interface (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/FocusEvent

## Examples

### Close a popover when focus leaves it

`focusout` bubbles, so one listener covers every field inside the popover.

```vue
<script setup lang="ts">
const emit = defineEmits<{ close: [] }>();

function onFocusOut(e: FocusEvent) {
  const popover = e.currentTarget as HTMLElement;
  if (!popover.contains(e.relatedTarget as Node | null)) emit("close");
}
</script>

<template>
  <div class="popover" @focusout="onFocusOut">
    <slot />
  </div>
</template>
```

## Edge cases

- One focus move fires `blur` and `focusout` on the old element, then `focus` and `focusin` on the new one.
- During `blur` and `focusout`, `document.activeElement` is `<body>`.
- A `focus()` call made while another move's events run abandons that move: its target never gets `focus`.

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
- [InputEvent](input-event.md)
- [DragEvent](drag-event.md)
