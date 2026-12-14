# clip-rule

> Sets which parts of a self-intersecting SVG clip path are inside.

Source: https://skathi.land/css/clip-rule/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/clip-rule

## Behavior

- The SVG renderer reads this property from the element's inline style or a stylesheet inside the SVG. An app stylesheet cannot set it.
- The SVG presentation attribute `clip-rule` also works.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `nonzero` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Instead: clip a badge to a ring with an attribute

```vue
<template>
  <svg viewBox="0 0 48 48" width="48" height="48">
    <defs>
      <clipPath id="ring">
        <path clip-rule="evenodd" d="M24 2a22 22 0 1 0 0 44a22 22 0 1 0 0-44zM24 12a12 12 0 1 0 0 24a12 12 0 1 0 0-24z" />
      </clipPath>
    </defs>
    <rect width="48" height="48" fill="#7aa2ff" clip-path="url(#ring)" />
  </svg>
</template>
```

## Edge cases

- In an app stylesheet, `clip-rule` has no effect and `sk dev` prints an advisory. `CSS.supports("clip-rule", "nonzero")` returns `false`.
