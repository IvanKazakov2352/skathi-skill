# fill-rule

> Sets which parts of a self-intersecting SVG shape are inside and filled.

Source: https://skathi.land/css/fill-rule/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/fill-rule

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `nonzero` | Supported | 0.2.0 |  |
| `evenodd` | Supported | 0.2.0 |  |

## Examples

### Cut the hole out of a ring icon

Both circles run the same direction, so under the default `nonzero` the inner one would be filled too.

```vue
<template>
  <svg class="status-ring" viewBox="0 0 24 24" width="16" height="16">
    <path d="M12 2a10 10 0 1 0 0 20a10 10 0 1 0 0-20zM12 7a5 5 0 1 0 0 10a5 5 0 1 0 0-10z" />
  </svg>
</template>

<style>
.status-ring {
  fill: #34c759;
  fill-rule: evenodd;
}
</style>
```

## Limitations

- Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead.

## Related

- [fill](fill.md)
