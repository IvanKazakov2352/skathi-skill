# cm

> An absolute length unit: one centimeter.

Source: https://skathi.land/css/unit-cm/

- Kind: Unit (Values and units)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/length

## Behavior

- Viewport size queries accept physical lengths. Container size queries accept them from 0.4. A constant expression such as `calc(1in + 1px)` also resolves to pixels.

## Examples

### Add a gutter to a wide print preview

The preview's ancestor must be a size or inline-size container.

```css
@container (min-width: 18cm) {
  .page-preview { padding: 24px; }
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
