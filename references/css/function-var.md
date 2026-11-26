# var()

> Inserts the value of a custom property.

Source: https://skathi.land/css/function-var/

- Kind: Function (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/var

## Behavior

- Fallbacks are supported.

## Examples

### Theme a component with tokens

```css
:root {
  --accent: #7aa2ff;
}
.button {
  background-color: var(--accent);
}
.button.danger {
  --accent: #ff5c5c;
}
```

### Fall back through a chain of tokens

```css
.toolbar {
  color: var(--toolbar-fg, var(--text, #e3e5e8));
  background-color: var(--toolbar-bg, var(--surface, #202225));
}
```

### Drive a style from component state

```vue
<script setup lang="ts">
defineProps<{ percent: number }>();
</script>

<template>
  <div class="progress" :style="{ '--progress': percent + '%' }">
    <div class="progress-fill" />
  </div>
</template>

<style>
.progress-fill {
  width: var(--progress);
  height: 4px;
  background-color: #7aa2ff;
}
</style>
```

## Edge cases

- A `var()` with no fallback whose property is not set makes the declaration invalid without an advisory. `var(--x,)` is an empty fallback, which is valid.
- `transition` and its longhands resolve `var()` for each element. For example, `transition: opacity var(--ms) linear` uses the element's computed `--ms`.
- Custom properties that refer to each other in a cycle are invalid on that element and its descendants, with an advisory.
- A substitution that grows past 64K characters stops with an advisory.
- `CSS.supports()` answers `true` for any declaration whose value contains `var()`, without checking what it will become.

## Related

- [Custom properties (`--*`)](custom-properties.md)
