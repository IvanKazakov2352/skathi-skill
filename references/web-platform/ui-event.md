# UIEvent

> The base interface of user interface events.

Source: https://skathi.land/web-platform/ui-event/

- Kind: Interface (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/UIEvent
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/uievents.rs)

## Syntax

```ts
interface UIEvent extends Event {
    readonly detail: number;
    readonly view: unknown;
    readonly which: number;
}
new UIEvent(type: string, eventInitDict?: UIEventInit): UIEvent
```

## Examples

### Select a word on double click and a line on triple click

`detail` on `click`, `mousedown` and `mouseup` is the click count.

```vue
<script setup lang="ts">
function onClick(e: MouseEvent) {
  if (e.detail === 2) selectWordAt(e.clientX, e.clientY);
  else if (e.detail === 3) selectLineAt(e.clientY);
}
declare function selectWordAt(x: number, y: number): void;
declare function selectLineAt(y: number): void;
</script>

<template>
  <canvas class="code-view" @click="onClick" />
</template>
```

## Edge cases

- `detail` is the click count on `click`, `auxclick`, `mousedown` and `mouseup`, `2` on `dblclick`, and `0` on every other event from the host.

## Types

### UIEventInit

```ts
interface UIEventInit extends EventInit {
    detail?: number;
}
```

## Related

- [Event](event.md)
- [CustomEvent](custom-event.md)
- [EventTarget](event-target.md)
- [MouseEvent](mouse-event.md)
- [PointerEvent](pointer-event.md)
- [KeyboardEvent](keyboard-event.md)
- [WheelEvent](wheel-event.md)
- [GestureEvent](gesture-event.md)
- [FocusEvent](focus-event.md)
- [InputEvent](input-event.md)
- [DragEvent](drag-event.md)
