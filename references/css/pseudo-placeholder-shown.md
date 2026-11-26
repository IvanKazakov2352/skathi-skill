# :placeholder-shown

> Matches an input or textarea that is showing its placeholder.

Source: https://skathi.land/css/pseudo-placeholder-shown/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:placeholder-shown

## Examples

### Instead: hide the clear button while the search is empty

```vue
<script setup lang="ts">
import { ref } from "vue";
const query = ref("");
</script>

<template>
  <div class="search" :class="{ empty: query === '' }">
    <input v-model="query" placeholder="Search" />
    <button class="clear" @click="query = ''">Clear</button>
  </div>
</template>

<style scoped>
.search.empty .clear {
  display: none;
}
</style>
```

## Edge cases

- A rule that uses it is dropped with an advisory; the other selectors of its list, as in `.a, .b:invalid`, still apply.
- In `querySelector()`, `querySelectorAll()` and `matches()` it matches nothing and logs an advisory; nothing is thrown.

## Instead

Key the style on an attribute or a class.
