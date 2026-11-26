# `v-bind()` in `<style>`

> Binds a CSS value in a Vue `<style>` block to component state.

Source: https://skathi.land/css/feature-v-bind-in-css/

- Kind: Feature (Stylesheets)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported

## Examples

### Resize a sidebar from a slider

The bound value is a string with its unit; a bare number would be written without one.

```vue
<script setup lang="ts">
import { computed, ref } from "vue";

const width = ref(240);
const sidebarWidth = computed(() => width.value + "px");
</script>

<template>
  <aside class="sidebar">
    <input v-model.number="width" type="range" min="180" max="400" />
    <slot />
  </aside>
</template>

<style scoped>
.sidebar {
  width: v-bind(sidebarWidth);
  flex-shrink: 0;
}
</style>
```

### Theme a component from a store field

```vue
<script setup lang="ts">
import { useTheme } from "../stores/theme";

const theme = useTheme();
</script>

<template>
  <button class="primary">Send</button>
</template>

<style scoped>
.primary {
  background: v-bind("theme.accent");
  color: v-bind("theme.onAccent");
}
</style>
```

## Edge cases

- Each bound value becomes a custom property on the component's root element (every root, for a fragment) and on its teleported children, so descendants that read it through `var()` update too.
- `null` or `undefined` is written as `initial`, and a number as its digits with no unit.
- A string `:style` on the root element keeps the bound custom properties; it does not wipe them.
