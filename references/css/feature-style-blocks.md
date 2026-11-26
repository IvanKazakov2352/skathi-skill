# `<style>` blocks and global stylesheets

> Styles written in a `<style>` block of a Vue single-file component or a Svelte component, or in a global `.css` file.

Source: https://skathi.land/css/feature-style-blocks/

- Kind: Feature (Stylesheets)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported

## Examples

### Style a settings panel from its own component

```vue
<script setup lang="ts">
import { ref } from "vue";

const dirty = ref(false);
</script>

<template>
  <section class="settings" :class="{ dirty }">
    <h2 class="settings-title">Notifications</h2>
    <label><input type="checkbox" @change="dirty = true" /> Desktop alerts</label>
  </section>
</template>

<style>
.settings {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 16px;
}
.settings.dirty .settings-title {
  color: #f5a524;
}
</style>
```

### Load a global theme sheet from the entry module

A `.css` file imported from script applies to every window of the app, like a `<style>` block without `scoped`.

```ts
import { createApp } from "vue";
import App from "./App.vue";
import "./styles/theme.css";

createApp(App).mount();
```

### Split a theme into partial sheets

```css
@import "./tokens.css";
@import "./compact.css" (max-width: 720px);

body {
  background: var(--surface);
  color: var(--text);
}
```

## Edge cases

- A local `@import` is inlined at build time. A path starting with `/` resolves from the app's root (the folder that holds `sk.config.json`); one that does not resolve is dropped with an advisory, and a file imported twice is included once.
- `@import` with a media query wraps the imported rules in that `@media` block.
- A relative `url()` in a `<style>` block resolves against the file that declares it.
- In `sk dev`, an edit to a `<style>` block's text swaps the CSS without reloading, so component state survives. Adding or removing `scoped`, `module` or `lang` reloads the app.
- `<style>` and local `<link rel="stylesheet">` tags in `index.html`'s `<head>` load before the app's own CSS, so a component rule of equal specificity wins over them; those in `<body>` load after it.

## Related

- [Scoped styles (`<style scoped>`)](feature-scoped-styles.md)
