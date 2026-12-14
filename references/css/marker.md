# marker

> Sets the markers drawn at the vertices of SVG paths, lines and polygons.

Source: https://skathi.land/css/marker/

- Kind: Shorthand (SVG properties in CSS)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/marker

## Behavior

- The SVG renderer reads this property from the element's inline style or a stylesheet inside the SVG. An app stylesheet cannot set it.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Instead: put an arrowhead on a connector

```vue
<template>
  <svg viewBox="0 0 120 40" width="120" height="40">
    <defs>
      <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
        <path d="M0 0L10 5L0 10z" fill="#9aa0a6" />
      </marker>
    </defs>
    <path d="M8 20H108" stroke="#9aa0a6" stroke-width="2" marker-end="url(#arrow)" />
  </svg>
</template>
```

## Edge cases

- In an app stylesheet, `marker` has no effect and `sk dev` prints an advisory. `CSS.supports("marker", "none")` returns `false`.

## Instead

For presentation attributes, use `marker-start`, `marker-mid` and `marker-end` on the path.
