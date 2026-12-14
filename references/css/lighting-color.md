# lighting-color

> Sets the light color of SVG lighting filter primitives.

Source: https://skathi.land/css/lighting-color/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/lighting-color

## Behavior

- The SVG renderer reads this property from the element's inline style or a stylesheet inside the SVG. An app stylesheet cannot set it.
- The SVG presentation attribute `lighting-color` also works.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `red` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Instead: color a lighting filter with an attribute

```vue
<template>
  <svg viewBox="0 0 64 64" width="64" height="64">
    <defs>
      <filter id="emboss">
        <feDiffuseLighting in="SourceAlpha" lighting-color="#fff4d6" surfaceScale="3">
          <feDistantLight azimuth="225" elevation="45" />
        </feDiffuseLighting>
        <feComposite in2="SourceAlpha" operator="in" />
      </filter>
    </defs>
    <rect x="8" y="8" width="48" height="48" rx="10" filter="url(#emboss)" />
  </svg>
</template>
```

## Edge cases

- In an app stylesheet, `lighting-color` has no effect and `sk dev` prints an advisory. `CSS.supports("lighting-color", "red")` returns `false`.
