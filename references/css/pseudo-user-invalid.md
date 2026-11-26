# :user-invalid

> Matches form fields that do not validate after the user has interacted with them.

Source: https://skathi.land/css/pseudo-user-invalid/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:user-invalid

## Examples

### Instead: flag an empty name only after the field loses focus

```vue
<script setup lang="ts">
import { computed, ref } from "vue";
const name = ref("");
const touched = ref(false);
const invalid = computed(() => touched.value && name.value.trim() === "");
</script>

<template>
  <input v-model="name" class="field" :class="{ invalid }" @blur="touched = true" />
</template>

<style scoped>
.field.invalid {
  border-color: #ff5c5c;
}
</style>
```

## Edge cases

- A rule that uses it is dropped with an advisory; the other selectors of its list, as in `.a, .b:invalid`, still apply.
- In `querySelector()`, `querySelectorAll()` and `matches()` it matches nothing and logs an advisory; nothing is thrown.

## Instead

Key the style on an attribute or a class.
