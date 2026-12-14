# flood-color

> Sets the color of the SVG `<feFlood>` and `<feDropShadow>` filter primitives.

Source: https://skathi.land/css/flood-color/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/flood-color

## Behavior

- The SVG renderer reads this property from the element's inline style or a stylesheet inside the SVG. An app stylesheet cannot set it.
- The SVG presentation attribute `flood-color` also works.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `red` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Instead: tint an SVG drop shadow with an attribute

```vue
<template>
  <svg viewBox="0 0 48 48" width="48" height="48">
    <defs>
      <filter id="glow">
        <feDropShadow dx="0" dy="0" stdDeviation="3" flood-color="#7aa2ff" />
      </filter>
    </defs>
    <circle cx="24" cy="24" r="12" fill="#7aa2ff" filter="url(#glow)" />
  </svg>
</template>
```

## Edge cases

- In an app stylesheet, `flood-color` has no effect and `sk dev` prints an advisory. `CSS.supports("flood-color", "red")` returns `false`.
