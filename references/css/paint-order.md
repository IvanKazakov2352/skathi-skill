# paint-order

> Sets the order the fill, stroke and markers of SVG shapes and text are painted in.

Source: https://skathi.land/css/paint-order/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/paint-order

## Behavior

- The SVG renderer reads this property from the element's inline style or a stylesheet inside the SVG. An app stylesheet cannot set it.
- The SVG presentation attribute `paint-order` also works.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `stroke` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Instead: outline SVG text behind its fill

```vue
<template>
  <svg viewBox="0 0 160 40" width="160" height="40">
    <text x="8" y="28" font-size="22" fill="#ffffff" stroke="#000000" stroke-width="4" paint-order="stroke">
      Live
    </text>
  </svg>
</template>
```

## Edge cases

- In an app stylesheet, `paint-order` has no effect and `sk dev` prints an advisory. `CSS.supports("paint-order", "stroke")` returns `false`.
