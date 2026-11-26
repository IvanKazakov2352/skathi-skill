# Container query units

> Lengths relative to the size of a query container, such as `cqw` and `cqh`.

Source: https://skathi.land/css/unit-container/

- Kind: Unit (Values and units)
- Status in Skathi: Supported since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/length

## Behavior

- `cqw` and `cqi` are a percent of the nearest `inline-size` or `size` container's content width, `cqh` and `cqb` of the nearest `size` container's content height; `cqmin` and `cqmax` take the smaller or larger. With no such container they use the window.
- Work in stylesheets, inline styles, `calc()` and `var()`.

## Examples

### Scale a heading with the card it sits in

```css
.card {
  container-type: inline-size;
}
.card h2 {
  font-size: clamp(14px, 6cqi, 28px);
}
```

## Edge cases

- A value with a container query unit is resolved per element, so elements that would otherwise share one computed style each compute their own.
- Under a container that has not been laid out yet the unit uses the window; the same frame restyles it once the container has a size.

## Limitations

- Inside `@keyframes` they resolve against the window.

## Related

- [@container](at-container.md)
