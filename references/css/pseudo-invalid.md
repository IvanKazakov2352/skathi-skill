# :invalid

> Matches form fields whose content does not validate.

Source: https://skathi.land/css/pseudo-invalid/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:invalid

## Examples

### Instead: flag an email field from computed validity

```vue
<script setup lang="ts">
import { computed, ref } from "vue";
const email = ref("");
const invalid = computed(() => email.value !== "" && !email.value.includes("@"));
</script>

<template>
  <input v-model="email" class="field" type="email" :aria-invalid="invalid" />
</template>

<style scoped>
.field[aria-invalid="true"] {
  border-color: #ff5c5c;
}
</style>
```

## Edge cases

- A rule that uses it is dropped with an advisory; the other selectors of its list, as in `.a, .b:invalid`, still apply.
- In `querySelector()`, `querySelectorAll()` and `matches()` it matches nothing and logs an advisory; nothing is thrown.

## Instead

Key the style on an attribute or a class.
