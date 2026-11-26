# Selection

> The range of text the user selected, or the caret position.

Source: https://skathi.land/web-platform/selection/

- Kind: Interface (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Selection

## Examples

### Quote the selected text into a reply

```vue
<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from "vue";

const selected = ref("");
const reply = ref("");
const update = () => (selected.value = getSelection()?.toString().trim() ?? "");

onMounted(() => document.addEventListener("selectionchange", update));
onBeforeUnmount(() => document.removeEventListener("selectionchange", update));
const quote = () => (reply.value = "> " + selected.value + "\n\n" + reply.value);
</script>

<template>
  <button :disabled="!selected" @click="quote">Quote</button>
  <textarea v-model="reply" />
</template>
```

## Edge cases

- Ctrl+C copies the selection; the `copy` event sees it.
- `user-select: none` starts no selection, and a press there keeps the current one.
- `modify()` does nothing and logs an advisory; move the boundaries with `collapse()` and `extend()`.
- `addRange()` is ignored while the selection already has a range.

## Related

- [Range](range.md)
