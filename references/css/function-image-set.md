# image-set()

> Picks the most suitable image from a set, for example by screen resolution.

Source: https://skathi.land/css/function-image-set/

- Kind: Function (Backgrounds and borders)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/image/image-set

## Examples

### Instead: Show a crisp logo at any display scale

An SVG stays sharp at every scale factor, which is what `image-set()` picks resolutions for.

```css
.logo {
  width: 120px;
  height: 32px;
  background: url("brand/logo.svg") center / contain no-repeat;
}
```

## Edge cases

- `background-image: image-set(…)` is not painted, with an advisory, and `CSS.supports()` returns `false` for it.

## Instead

Write one `url()` or a standard gradient.

## Related

- [background-image](background-image.md)
