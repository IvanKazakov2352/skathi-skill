# :indeterminate

> Matches a checkbox in an indeterminate state, partly checked.

Source: https://skathi.land/css/pseudo-indeterminate/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:indeterminate

## Examples

### Dim a select-all checkbox while only some rows are picked

```vue
<script setup lang="ts">
import { computed, ref } from "vue";
const rows = ref([true, false, true]);
const all = computed(() => rows.value.every(Boolean));
const some = computed(() => rows.value.some(Boolean) && !all.value);
</script>

<template>
  <input type="checkbox" class="all" :checked="all" :indeterminate="some" />
</template>

<style scoped>
.all:indeterminate {
  opacity: 0.6;
}
</style>
```

## Edge cases

- It matches a checkbox whose `indeterminate` property is true; a click clears it. Radio buttons and progress bars never match.
