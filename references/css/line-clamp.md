# line-clamp

> Limits a block's content to a number of lines.

Source: https://skathi.land/css/line-clamp/

- Kind: Shorthand (Typography and text)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/line-clamp

## Behavior

- `none` cannot undo an earlier clamp.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `2` | Supported | 0.2.0 |  |
| `none` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Expand a clamped message preview on click

The clamp lives on its own class because `line-clamp: none` cannot undo it.

```vue
<script setup lang="ts">
import { ref } from "vue";

defineProps<{ body: string }>();
const expanded = ref(false);
</script>

<template>
  <div class="preview" :class="{ clamped: !expanded }" @click="expanded = !expanded">
    {{ body }}
  </div>
</template>

<style scoped>
.clamped {
  line-clamp: 3;
  overflow: hidden;
  text-overflow: ellipsis;
}
</style>
```

## Edge cases

- A fractional count is truncated: `2.5` clamps to two lines.
- `-webkit-line-clamp` works on its own; `display: -webkit-box` and `-webkit-box-orient: vertical` are not needed.

## Limitations

- No ellipsis is drawn unless `text-overflow: ellipsis` is set too.
- `none` and `0` print an advisory and cannot undo an earlier clamp; put the clamp on a class and remove the class instead.

## Related

- [text-overflow](text-overflow.md)
