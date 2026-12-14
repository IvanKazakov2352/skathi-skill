# stroke

> Sets the paint used to outline an SVG shape or text.

Source: https://skathi.land/css/stroke/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/stroke

## Behavior

- Colors and `none` are supported.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `red` | Supported | 0.2.0 |  |

## Examples

### Draw outline icons in the text color

```css
.outline-icon {
  fill: none;
  stroke: currentColor;
  stroke-width: 1.5;
  stroke-linecap: round;
  stroke-linejoin: round;
}
```

### Highlight the selected series in a chart

Toggle `selected` from your component; a `stroke` in a `:hover` rule is not applied.

```css
.series {
  fill: none;
  stroke: #5f6b7a;
}
.series.selected {
  stroke: #7aa2ff;
  stroke-width: 3;
}
```

## Edge cases

- A CSS rule beats a `stroke` attribute on the same element, and a shape's own attribute beats a value it would inherit from a rule on the `<svg>`.

## Limitations

- A `url(#…)` paint server from a CSS rule draws in `currentColor`.
- Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class, or use `stroke: currentColor` and change `color` in the state rule.

## Related

- [fill](fill.md)
- [stroke-width](stroke-width.md)
- [stroke-opacity](stroke-opacity.md)
