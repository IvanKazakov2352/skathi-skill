# :checked

> Matches checkboxes, radio buttons and options that are checked or selected.

Source: https://skathi.land/css/pseudo-checked/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:checked

## Examples

### Build a toggle switch on a button

```vue
<script setup lang="ts">
import { ref } from "vue";
const notify = ref(true);
</script>

<template>
  <button class="switch" role="switch" :checked="notify" :aria-checked="notify" @click="notify = !notify">
    <span class="knob" />
  </button>
</template>

<style scoped>
.switch {
  display: flex;
  width: 36px;
  padding: 2px;
  border-radius: 10px;
  background-color: #3a3f47;
}
.switch:checked {
  justify-content: flex-end;
  background-color: #4c8dff;
}
.knob {
  width: 16px;
  height: 16px;
  border-radius: 8px;
  background-color: #ffffff;
}
</style>
```

## Edge cases

- On a checkbox or radio button it follows the control's state, as `input.checked` reads it, and on an `<option>` it matches the selected one. A click, Space, `v-model` and `bind:checked` update the match.
- On any other element it reads the `checked` attribute, and `checked="false"` does not match, so a boolean binding works on a `<button>` as in the example.
