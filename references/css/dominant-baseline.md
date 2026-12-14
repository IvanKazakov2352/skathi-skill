# dominant-baseline

> Sets the baseline used to align SVG text.

Source: https://skathi.land/css/dominant-baseline/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/dominant-baseline

## Behavior

- The SVG renderer reads this property from the element's inline style or a stylesheet inside the SVG. An app stylesheet cannot set it.
- The SVG presentation attribute `dominant-baseline` also works.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `middle` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Instead: center a label vertically in a chip

```vue
<template>
  <svg viewBox="0 0 64 24" width="64" height="24">
    <rect width="64" height="24" rx="12" fill="#ffffff14" />
    <text x="32" y="12" text-anchor="middle" dominant-baseline="middle" font-size="11" fill="currentColor">
      Beta
    </text>
  </svg>
</template>
```

## Edge cases

- In an app stylesheet, `dominant-baseline` has no effect and `sk dev` prints an advisory. `CSS.supports("dominant-baseline", "middle")` returns `false`.
