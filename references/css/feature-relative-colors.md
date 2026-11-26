# Relative colors

> Derives a new color from an origin color by adjusting its channels, as in `rgb(from red r g b / 50%)`.

Source: https://skathi.land/css/feature-relative-colors/

- Kind: Feature (Color)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value/rgb

## Behavior

- The origin can be a literal color, `currentColor` or a `var()`.

## Examples

### Tint a drop target from its border color

```css
.drop-target {
  border: 2px dashed #0969da;
  background-color: rgb(from #0969da r g b / 10%);
}

.drop-target.active {
  background-color: oklch(from #0969da l c h / 20%);
}
```

### Dim secondary text from the surrounding color

In `color`, `currentColor` is the parent's color, so the meta line follows whatever color its message has.

```css
.message-meta {
  font-size: 12px;
  color: rgb(from currentColor r g b / 60%);
}
```

## Edge cases

- `currentColor` works as the origin: in `color` it is the parent's color, in any other property the element's own.

## Related

- [color-mix()](function-color-mix.md)
- [rgb()](function-rgb.md)
- [oklch()](function-oklch.md)
