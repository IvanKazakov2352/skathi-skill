# DragEvent

> An event of a drag-and-drop interaction.

Source: https://skathi.land/web-platform/drag-event/

- Kind: Interface (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/DragEvent
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/uievents.rs)

## Syntax

```ts
interface DragEvent extends MouseEvent {
    readonly dataTransfer: DataTransfer | null;
}
new DragEvent(type: string, eventInitDict?: MouseEventInit & { dataTransfer?: DataTransfer | null; }): DragEvent
```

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

- A left press on a `draggable="true"` element starts a drag when the pointer exceeds the platform threshold on either axis. Windows uses the system drag distance. Releasing over an accepting target fires `drop`, then `dragend`, and suppresses `click`.
- Escape cancels the drag, and a drag ends at the window's edge.
- `setDragImage` does nothing: no drag image is drawn.
- A file dragged in from the desktop reaches the receiving window through dragenter, dragover, dragleave and drop. Read its files in the drop handler.

## Types

### DataTransfer

```ts
interface DataTransfer {
    dropEffect: "none" | "copy" | "link" | "move";
    effectAllowed: "none" | "copy" | "copyLink" | "copyMove" | "link" | "linkMove" | "move" | "all" | "uninitialized";
    readonly items: DataTransferItemList;
    readonly types: readonly string[];
    readonly files: FileList;
    getData(format: string): string;
    setData(format: string, data: string): void;
    clearData(format?: string): void;
    setDragImage(image: Element, x: number, y: number): void;
}
new DataTransfer(): DataTransfer
```

### MouseEventInit

```ts
interface MouseEventInit extends UIEventInit, EventModifierInit {
    screenX?: number;
    screenY?: number;
    clientX?: number;
    clientY?: number;
    movementX?: number;
    movementY?: number;
    button?: number;
    buttons?: number;
    relatedTarget?: unknown;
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
- [InputEvent](input-event.md)
