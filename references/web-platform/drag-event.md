# DragEvent

> An event of a drag-and-drop interaction.

Source: https://skathi.land/web-platform/drag-event/

- Kind: Interface (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/DragEvent

## Examples

### Reorder a list by dragging

Cancelling `dragover` is what makes an element a drop target.

```vue
<script setup lang="ts">
const tasks = defineModel<string[]>({ required: true });

const onDragStart = (e: DragEvent, from: number) => e.dataTransfer!.setData("text/plain", String(from));

function onDrop(e: DragEvent, to: number) {
  const from = Number(e.dataTransfer!.getData("text/plain"));
  const next = [...tasks.value];
  next.splice(to, 0, next.splice(from, 1)[0]!);
  tasks.value = next;
}
</script>

<template>
  <ul>
    <li v-for="(task, i) in tasks" :key="task" draggable="true"
      @dragstart="onDragStart($event, i)" @dragover.prevent @drop="onDrop($event, i)">{{ task }}</li>
  </ul>
</template>
```

## Edge cases

- A drag starts after a left press on a `draggable="true"` element moves more than 4 px; the release fires `drop`, then `dragend`, and no `click`.
- Escape cancels the drag, and a drag ends at the window's edge.
- `setDragImage` does nothing: no drag image is drawn.
- A file dragged in from the desktop reaches the receiving window through dragenter, dragover, dragleave and drop. Read its files in the drop handler.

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
- [InputEvent](input-event.md)
