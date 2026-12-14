# white-space

> Sets how white space and line breaks in text are collapsed and wrapped.

Source: https://skathi.land/css/white-space/

- Kind: Property (Typography and text)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/white-space

## Behavior

- All values are supported.
- On an `<sk-editor>`, `pre` and `nowrap` turn off soft wrapping and lines scroll sideways; the other values wrap. Spaces are always kept there, and an ancestor's value does not reach it.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `break-spaces` | Partial | 0.2.0 | Behaves as `pre-wrap`. |
| `normal` | Supported | 0.2.0 |  |
| `nowrap` | Supported | 0.2.0 |  |

## Examples

### Keep a menu shortcut on one line

```css
.menu-item {
  display: flex;
  justify-content: space-between;
  gap: 24px;
}

.menu-item .shortcut {
  white-space: nowrap;
}
```

### Show a log message with its line breaks

```vue
<script setup lang="ts">
defineProps<{ message: string }>();
</script>

<template>
  <div class="log-entry">{{ message }}</div>
</template>

<style scoped>
.log-entry {
  white-space: pre-wrap;
  font-family: ui-monospace, monospace;
}
</style>
```

## Edge cases

- `nowrap` and `pre` never break a line, even with `overflow-wrap: anywhere`; `pre-wrap` does break a long word under it.
- `pre-line` collapses runs of spaces and keeps line breaks.

## Related

- [white-space-collapse](white-space-collapse.md)
- [text-wrap](text-wrap.md)
- [tab-size](tab-size.md)
