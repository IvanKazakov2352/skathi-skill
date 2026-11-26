# Q

> An absolute length unit: a quarter of a millimeter.

Source: https://skathi.land/css/unit-q/

- Kind: Unit (Values and units)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/length

## Behavior

- Viewport size queries accept physical lengths. Container size queries accept them from 0.4. A constant expression such as `calc(1in + 1px)` also resolves to pixels.

## Examples

### Fit a label in a narrow container

`1Q` is about `0.945px`.

```css
@container (max-width: 200Q) {
  .label { font-size: 12px; }
}
```

## Limitations

- A bare physical length in a declaration such as `width: 1in` leaves the previous width in effect.

## Instead

Use CSS pixels for a size declaration. One CSS inch equals 96 CSS pixels.

## Related

- [px](unit-px.md)
- [@media (width)](media-width.md)
- [@container](at-container.md)
- [calc()](function-calc.md)
