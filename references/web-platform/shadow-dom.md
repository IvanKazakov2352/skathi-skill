# Shadow DOM

> Attaches an encapsulated DOM tree to an element.

Source: https://skathi.land/web-platform/shadow-dom/

- Kind: API (DOM and events)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/API/ShadowRoot

## Examples

### Instead: encapsulate a widget's styles with a scoped component

Scoped styles stay inside the component, and slots take the place of shadow DOM slots.

```vue
<script setup lang="ts">
defineProps<{ label: string }>();
</script>

<template>
  <span class="badge"><slot name="icon" />{{ label }}</span>
</template>

<style scoped>
.badge { display: inline-flex; gap: 4px; padding: 2px 8px; border-radius: 999px; }
</style>
```

## Instead

Use Vue components.

## Related

- [Custom elements](custom-elements.md)
