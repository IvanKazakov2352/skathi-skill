# :disabled

> Matches form controls that are disabled.

Source: https://skathi.land/css/pseudo-disabled/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:disabled

## Examples

### Dim the save button while a save runs

```vue
<script setup lang="ts">
import { ref } from "vue";
const props = defineProps<{ save: () => Promise<void> }>();
const saving = ref(false);
async function saveDraft() {
  saving.value = true;
  await props.save().finally(() => (saving.value = false));
}
</script>

<template>
  <button class="save" :disabled="saving" @click="saveDraft">Save</button>
</template>

<style scoped>
.save {
  transition: opacity 150ms;
}
.save:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
</style>
```

## Edge cases

- It reads the `disabled` attribute of any element, not only form controls.
- It is part of the element's base style, not a pointer state: a `transition` on the base rule animates the change, and it works inside `:not()`, `:is()` and `:has()`.
