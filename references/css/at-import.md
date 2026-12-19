# @import

> Imports the rules of another stylesheet.

Source: https://skathi.land/css/at-import/

- Kind: At-rule (At-rules)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@import

## Behavior

- `sk dev` and `sk build` inline local files.

## Examples

### Split the app's stylesheet into files

```css
@import "./tokens.css";
@import "./layout.css";
@import "./compact.css" (max-width: 700px);
```

### Share form styles between components

```vue
<template>
  <form class="settings">
    <input class="field" placeholder="Display name" />
  </form>
</template>

<style scoped>
@import "../styles/forms.css";
.settings {
  display: flex;
  flex-direction: column;
  gap: 8px;
}
</style>
```

## Edge cases

- A media query after the URL wraps the imported rules in `@media`, as `compact.css` is in the first example. A layer or feature condition wraps the imported rules in `@layer` or `@supports`.
- A path that does not resolve to a file is dropped with a warning. Paths starting with `/` resolve from the app root, `./` and `../` from the importing file, and bare names from packages.
- Each import expands independently. An import that would close a cycle is skipped.
- Relative `url()`s inside an imported file resolve against that file, not the importing one.

## Limitations

- Remote URLs are not imported.
