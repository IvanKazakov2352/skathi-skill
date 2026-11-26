# prompt

> Asks the user for a line of text in a modal dialog.

Source: https://skathi.land/web-platform/prompt/

- Kind: Method (DOM and events)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/API/Window/prompt

## Behavior

- Shows no dialog: it logs an advisory once and returns `null`, as if the user canceled.

## Examples

### Instead: ask for a name in an inline field

```vue
<script setup lang="ts">
import { ref } from "vue";

const emit = defineEmits<{ rename: [name: string] }>();
const editing = ref(false);
const name = ref("");

function submit() {
  if (name.value.trim()) emit("rename", name.value.trim());
  editing.value = false;
}
</script>

<template>
  <button v-if="!editing" @click="editing = true">Rename</button>
  <form v-else role="dialog" aria-label="Rename" @submit.prevent="submit">
    <input v-model="name" placeholder="New name" />
    <button type="submit">Save</button>
    <button type="button" @click="editing = false">Cancel</button>
  </form>
</template>
```

## Edge cases

- The default value passed as the second argument is ignored: the result is always `null`.

## Instead

Ask in the app's own UI, such as a Vue component with `role="dialog"`.

## Related

- [alert](alert.md)
- [confirm](confirm.md)
