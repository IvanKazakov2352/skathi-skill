# font-size

> Sets the size of an element's text.

Source: https://skathi.land/css/font-size/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-size

## Behavior

- Lengths, `%`, keywords, `smaller` / `larger` and `calc()` are supported.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `12px` | Supported | 0.2.0 |  |
| `larger` | Supported | 0.2.0 |  |

## Examples

### Scale a panel's type from one base size

```css
.settings {
  font-size: 14px;
}

.settings h2 {
  font-size: 1.25em;
}

.settings .hint {
  font-size: smaller;
}
```

### Animate a density toggle

```vue
<script setup lang="ts">
import { ref } from "vue";

const compact = ref(false);
</script>

<template>
  <div class="inbox" :class="{ compact }">
    <button @click="compact = !compact">Density</button>
    <div class="subject">Quarterly report draft</div>
  </div>
</template>

<style scoped>
.subject {
  font-size: 15px;
  transition: font-size 150ms ease-out;
}

.compact .subject {
  font-size: 13px;
}
</style>
```

## Edge cases

- `em` and `%` resolve against the parent's font size; `smaller` and `larger` divide or multiply the parent's size by 1.2.
- Keywords are fixed sizes, independent of the parent: `small` is `13px`, `medium` `16px`, `large` `18px`, `x-large` `24px`, `xx-large` `32px`.
- A `calc()` that comes out negative is clamped to `0`.
- `getComputedStyle(el).fontSize` reports the resolved size in px.

## Related

- [font](font.md)
