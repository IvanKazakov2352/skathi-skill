# @scope

> Scopes styles to a subtree of the document, with an optional lower boundary.

Source: https://skathi.land/css/at-scope/

- Kind: At-rule (At-rules)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@scope

## Examples

### Instead: keep a card's title style inside the card component

Only elements this component's template renders match `.title`; content passed in through the slot keeps its own styles.

```vue
<script setup lang="ts">
defineProps<{ title: string }>();
</script>

<template>
  <article class="card">
    <h3 class="title">{{ title }}</h3>
    <slot />
  </article>
</template>

<style scoped>
.title {
  font-size: 14px;
  font-weight: 600;
}
</style>
```

## Edge cases

- The whole block, rules inside included, is ignored with an advisory.

## Instead

Use `<style scoped>`.

## Related

- [Scoped styles (`<style scoped>`)](feature-scoped-styles.md)
