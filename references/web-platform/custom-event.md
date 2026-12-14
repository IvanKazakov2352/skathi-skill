# CustomEvent

> An event that carries application data in its `detail`.

Source: https://skathi.land/web-platform/custom-event/

- Kind: Interface (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/CustomEvent
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/events.rs)

## Syntax

```ts
interface CustomEvent<T = unknown> extends Event {
    readonly detail: T;
}
new CustomEvent<T = unknown>(type: string, eventInitDict?: CustomEventInit<T>): CustomEvent<T>
```

## Examples

### Announce a saved document to the rest of the window

```ts
type SavedDoc = { id: string; title: string };

export const appEvents = new EventTarget();

export function announceSaved(doc: SavedDoc) {
  appEvents.dispatchEvent(new CustomEvent<SavedDoc>("doc-saved", { detail: doc }));
}

appEvents.addEventListener("doc-saved", (e) => {
  console.log("saved", (e as CustomEvent<SavedDoc>).detail.title);
});
```

### Bubble a custom event out of a native element

Without `bubbles: true` only listeners on the button itself would hear it.

```vue
<script setup lang="ts">
import { onMounted, ref } from "vue";

const emit = defineEmits<{ pick: [color: string] }>();
const palette = ref<HTMLElement | null>(null);

onMounted(() => palette.value!.addEventListener("swatch-pick", (e) => emit("pick", (e as CustomEvent<string>).detail)));
const pick = (color: string, e: MouseEvent) =>
  e.currentTarget!.dispatchEvent(new CustomEvent("swatch-pick", { detail: color, bubbles: true }));
</script>

<template>
  <div ref="palette" class="palette">
    <button v-for="c in ['#e11d48', '#2563eb']" :key="c" :style="{ background: c }" @click="pick(c, $event)" />
  </div>
</template>
```

## Edge cases

- A template listener such as `@swatch-pick` on a native element is not registered for an event the host does not deliver; `sk dev` says the handler will never fire. Add it with `addEventListener`, or use a component `emit`.

## Types

### CustomEventInit

```ts
interface CustomEventInit<T = unknown> extends EventInit {
    detail?: T;
}
```

## Related

- [Event](event.md)
- [EventTarget](event-target.md)
- [UIEvent](ui-event.md)
- [MouseEvent](mouse-event.md)
- [PointerEvent](pointer-event.md)
- [KeyboardEvent](keyboard-event.md)
- [WheelEvent](wheel-event.md)
- [GestureEvent](gesture-event.md)
- [FocusEvent](focus-event.md)
- [InputEvent](input-event.md)
- [DragEvent](drag-event.md)
