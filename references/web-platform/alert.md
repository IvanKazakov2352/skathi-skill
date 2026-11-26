# alert

> Shows a message in a modal dialog.

Source: https://skathi.land/web-platform/alert/

- Kind: Method (DOM and events)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/API/Window/alert

## Behavior

- Shows no dialog: it logs an advisory once and returns right away.

## Examples

### Instead: show the message in a banner

```vue
<script setup lang="ts">
import { ref } from "vue";

const message = ref<string | null>(null);
const show = (text: string) => (message.value = text);
</script>

<template>
  <button @click="show('Export finished.')">Export</button>
  <div v-if="message" role="alert" class="banner">
    {{ message }}
    <button @click="message = null">Dismiss</button>
  </div>
</template>
```

## Edge cases

- Code after `alert()` runs at once instead of waiting for the user.
- The advisory is logged on the first call only; later calls are silent.

## Instead

Ask in the app's own UI, such as a Vue component with `role="dialog"`.

## Related

- [confirm](confirm.md)
- [prompt](prompt.md)
