# Class selector

> Matches elements by class, such as `.card`.

Source: https://skathi.land/css/selector-class/

- Kind: Selector (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/Class_selectors

## Examples

### Mark the selected folder from component state

```vue
<script setup lang="ts">
import { ref } from "vue";
const folders = ["Inbox", "Drafts", "Archive"];
const selected = ref("Inbox");
</script>

<template>
  <nav class="folders">
    <button v-for="name in folders" :key="name" class="folder" :class="{ selected: selected === name }" @click="selected = name">
      {{ name }}
    </button>
  </nav>
</template>

<style scoped>
.folder {
  color: #9aa0a6;
}
.folder.selected {
  color: #ffffff;
  background-color: #2b2f36;
}
</style>
```

## Edge cases

- Class names compare case-sensitively: `.Selected` does not match `class="selected"`.
