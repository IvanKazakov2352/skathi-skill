# confirm

> Asks the user to confirm or cancel in a modal dialog.

Source: https://skathi.land/web-platform/confirm/

- Kind: Method (DOM and events)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/API/Window/confirm

## Behavior

- Shows no dialog: it logs an advisory once and returns `false`, as if the user canceled.

## Examples

### Instead: ask in a dialog component and await the answer

```vue
<script setup lang="ts">
import { ref } from "vue";

const emit = defineEmits<{ delete: [] }>();
const pending = ref<((ok: boolean) => void) | null>(null);

const ask = () => new Promise<boolean>((resolve) => (pending.value = resolve));
function answer(ok: boolean) {
  pending.value?.(ok);
  pending.value = null;
}

async function deleteDraft() {
  if (await ask()) emit("delete");
}
</script>

<template>
  <button @click="deleteDraft">Delete draft</button>
  <div v-if="pending" class="overlay">
    <div role="dialog" aria-labelledby="confirm-title" class="dialog">
      <h2 id="confirm-title">Delete this draft?</h2>
      <button @click="answer(false)">Cancel</button>
      <button @click="answer(true)">Delete</button>
    </div>
  </div>
</template>

<style scoped>
.overlay { position: fixed; inset: 0; display: flex; align-items: center; justify-content: center; }
</style>
```

## Edge cases

- Code guarded by `if (confirm(...))` never runs, so a destructive action behind it is skipped rather than done without asking.

## Instead

Ask in the app's own UI, such as a Vue component with `role="dialog"`.

## Related

- [alert](alert.md)
- [prompt](prompt.md)
