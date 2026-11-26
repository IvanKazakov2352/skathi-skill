# Scoped styles (`<style scoped>`)

> Styles that apply only to the component that declares them: `<style scoped>` in Vue, component styles in Svelte.

Source: https://skathi.land/css/feature-scoped-styles/

- Kind: Feature (Stylesheets)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported

## Behavior

- `:deep()`, `:slotted()` and `:global()` work as the framework compiles them.

## Examples

### Keep a card's class names from leaking into the rest of the app

```vue
<script setup lang="ts">
defineProps<{ title: string; unread: number }>();
</script>

<template>
  <article class="card">
    <h3 class="title">{{ title }}</h3>
    <span v-if="unread" class="badge">{{ unread }}</span>
  </article>
</template>

<style scoped>
.card {
  display: flex;
  align-items: center;
  gap: 8px;
}
.badge {
  padding: 0 6px;
  border-radius: 9999px;
  background: #e5484d;
}
</style>
```

### Restyle a child component's inner parts

The first rule reaches `SearchField`'s root element as it is; the `<input>` inside it needs `:deep()`.

```vue
<script setup lang="ts">
import SearchField from "./SearchField.vue";
</script>

<template>
  <header class="titlebar">
    <SearchField class="titlebar-search" />
  </header>
</template>

<style scoped>
.titlebar-search {
  width: 280px;
}
.titlebar-search :deep(input) {
  height: 28px;
  border-radius: 6px;
}
</style>
```

## Edge cases

- A child component's root element carries the parent's scope id as well as its own, so a parent's scoped rule styles the child's root without `:deep()`, but not the child's inner elements.
- Elements created with `document.createElement()` carry no scope id, so scoped rules do not match them; a `:deep()` rule on a scoped ancestor does.

## Related

- [`<style>` blocks and global stylesheets](feature-style-blocks.md)
- [@scope](at-scope.md)
