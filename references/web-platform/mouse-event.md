# MouseEvent

> An event from a pointing device such as a mouse.

Source: https://skathi.land/web-platform/mouse-event/

- Kind: Interface (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/MouseEvent
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/uievents.rs)

## Syntax

```ts
interface MouseEvent extends UIEvent {
    readonly ctrlKey: boolean;
    readonly shiftKey: boolean;
    readonly altKey: boolean;
    readonly metaKey: boolean;
    readonly screenX: number;
    readonly screenY: number;
    readonly clientX: number;
    readonly clientY: number;
    readonly pageX: number;
    readonly pageY: number;
    readonly offsetX: number;
    readonly offsetY: number;
    readonly movementX: number;
    readonly movementY: number;
    readonly x: number;
    readonly y: number;
    readonly button: number;
    readonly buttons: number;
    readonly relatedTarget: unknown;
    getModifierState(keyArg: string): boolean;
}
new MouseEvent(type: string, eventInitDict?: MouseEventInit): MouseEvent
```

## Examples

### Open a context menu at the pointer

```vue
<script setup lang="ts">
import { ref } from "vue";

const menu = ref<{ x: number; y: number } | null>(null);
const open = (e: MouseEvent) => (menu.value = { x: e.clientX, y: e.clientY });
</script>

<template>
  <div class="canvas-area" @contextmenu.prevent="open" @click="menu = null">
    <ul v-if="menu" class="menu" :style="{ left: menu.x + 'px', top: menu.y + 'px' }">
      <li>Paste</li>
      <li>Select all</li>
    </ul>
  </div>
</template>

<style scoped>
.menu { position: fixed; }
</style>
```

### Close a tab with a middle click

```vue
<script setup lang="ts">
defineProps<{ title: string }>();
const emit = defineEmits<{ close: [] }>();
const onAuxClick = (e: MouseEvent) => e.button === 1 && emit("close");
</script>

<template>
  <div class="tab" @auxclick="onAuxClick">{{ title }}</div>
</template>
```

## Edge cases

- On events from the host, `pageX` and `pageY` equal `clientX` and `clientY`. `offsetX` and `offsetY` are measured from the target's padding edge when first read.
- `buttons` is already `0` on `mouseup`, `click`, `dblclick`, `auxclick` and `contextmenu`.
- A finger's long press fires `contextmenu` with `button` `2` while the finger is still down, and no `click` follows when it lifts.
- At most one `mousemove` is delivered per frame; that frame's `mouseleave` and `mouseenter` come before it.
- When the pointer moves from one element to another, `mouseleave` and `mouseenter` can come in either order.

## Types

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
- [PointerEvent](pointer-event.md)
- [KeyboardEvent](keyboard-event.md)
- [WheelEvent](wheel-event.md)
- [GestureEvent](gesture-event.md)
- [FocusEvent](focus-event.md)
- [InputEvent](input-event.md)
- [DragEvent](drag-event.md)
