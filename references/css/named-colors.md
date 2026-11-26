# Named colors

> Keywords such as `red` or `rebeccapurple` that name a color.

Source: https://skathi.land/css/named-colors/

- Kind: Feature (Color)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/named-color

## Examples

### Color presence dots by status

```css
.status-dot.online {
  background-color: limegreen;
}

.status-dot.busy {
  background-color: crimson;
}

.status-dot.away {
  background-color: goldenrod;
}
```

## Edge cases

- `getComputedStyle(el).color` reports a named color as `rgb()`: `rebeccapurple` reads back as `rgb(102, 51, 153)`.

## Related

- [Hex colors](hex-colors.md)
- [rgb()](function-rgb.md)
