# Attribute selectors

> Match elements by the presence or value of an attribute, such as `[type="checkbox"]`.

Source: https://skathi.land/css/selector-attribute/

- Kind: Selector (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/Attribute_selectors

## Behavior

- Every operator and the `i` flag are supported.

## Examples

### Style a panel by its open state

```css
.panel[data-state="open"] {
  border-color: #4c8dff;
}
.panel[data-state="closed"] .panel-body {
  display: none;
}
```

### Underline the selected tab from an ARIA attribute

```vue
<script setup lang="ts">
import { ref } from "vue";
const tabs = ["General", "Audio", "Video"];
const active = ref("General");
</script>

<template>
  <div class="tabs" role="tablist">
    <button v-for="tab in tabs" :key="tab" role="tab" :aria-selected="tab === active" @click="active = tab">
      {{ tab }}
    </button>
  </div>
</template>

<style scoped>
[role="tab"][aria-selected="true"] {
  border-bottom: 2px solid #4c8dff;
}
</style>
```

### Tint PDF attachments whatever the case of the extension

```css
.attachment[data-name$=".pdf" i] .icon {
  background-color: #d93025;
}
```

## Edge cases

- Values compare case-sensitively unless the selector ends with `i`: `[data-state="OPEN"]` does not match `data-state="open"`.
- An empty `class` attribute counts as absent, so `[class]` does not match `class=""`.
- The `hidden` attribute maps to `display: none` below every author rule: any rule that sets `display` on the element shows it again, while your own `[hidden] { display: none }` is an ordinary rule that wins by specificity.
