# hyphens

> Sets whether words are hyphenated when text wraps.

Source: https://skathi.land/css/hyphens/

- Kind: Property (Typography and text)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/hyphens

## Examples

### Let a long German label break at a soft hyphen

```vue
<script setup lang="ts">
const label = "Benachrichtigungs\u00ADeinstellungen";
</script>

<template>
  <div class="setting-label">{{ label }}</div>
</template>

<style scoped>
.setting-label {
  width: 140px;
  hyphens: manual;
}
</style>
```

### Never hyphenate product names

```css
.product-name {
  font-weight: 600;
  hyphens: none;
}
```

## Edge cases

- A line that breaks at a soft hyphen ends with a visible hyphen. With `none`, a soft hyphen is no break opportunity at all.
- `<wbr>` is a break opportunity too.
- `CSS.supports("hyphens", "auto")` returns `false`, though `auto` applies as `manual`.

## Limitations

- Breaks only at soft hyphens (`&shy;`): there is no dictionary.
