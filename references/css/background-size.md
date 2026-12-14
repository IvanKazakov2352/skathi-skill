# background-size

> Sets the size of background images.

Source: https://skathi.land/css/background-size/

- Kind: Property (Backgrounds and borders)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/background-size

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `cover` | Supported | 0.2.0 |  |
| `10px 20px` | Supported | 0.2.0 |  |

## Examples

### Fit an album cover without cropping

```css
.cover {
  width: 200px;
  height: 200px;
  background: #111 url("covers/single.png") center / contain no-repeat;
}
```

### Tile a dot grid behind a canvas

```css
.canvas {
  background-color: #fafafa;
  background-image: radial-gradient(#d4d4d8 1.5px, transparent 1.5px);
  background-size: 20px 20px;
}
```

## Edge cases

- A gradient tiles only when `background-size` gives both axes (`20px 20px`). With `auto`, `cover`, `contain` or a single value, the gradient fills the box.
- Percentages resolve against the padding box: `200% 100%` makes an image twice the box's width.

## Related

- [background](background.md)
