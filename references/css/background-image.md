# background-image

> Sets one or more images or gradients as the background of an element.

Source: https://skathi.land/css/background-image/

- Kind: Property (Backgrounds and borders)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/background-image

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `url()` | Supported | 0.2.0 | Raster images and SVG. |
| `gradients` | Supported | 0.2.0 |  |
| `image-set()` | Not planned | 0.2.0 | Write one `url()` or a standard gradient. |
| `cross-fade()` | Not planned | 0.2.0 | Write one `url()` or a standard gradient. |
| `element()` | Not planned | 0.2.0 | Write one `url()` or a standard gradient. |
| `-webkit-gradient()` | Not planned | 0.2.0 | Write one `url()` or a standard gradient. |
| `none` | Supported | 0.2.0 |  |
| `url(a.png)` | Supported | 0.2.0 |  |
| `mesh-gradient(2 2, red, blue, lime 0% 90%, white)` | Supported | 0.2.0 |  |

## Examples

### Show a placeholder pattern behind an empty canvas

```css
.board {
  height: 100%;
  background-color: #0f172a;
  background-image: radial-gradient(#334155 1px, transparent 1px);
  background-size: 16px 16px;
}
```

### Use an SVG file as a decorative background

```css
.empty-state {
  height: 240px;
  background-image: url("illustrations/empty-inbox.svg");
  background-position: center;
  background-repeat: no-repeat;
  background-size: contain;
}
```

## Edge cases

- A relative `url()` resolves the way an `<img src>` does, against the app root, not against the stylesheet's location.
- An image that fails to load is not painted, and an advisory names the URL.
- The image paints in the padding box and scrolls with the content inside a scroll container.
- A layer that would need more than 4096 tiles to cover the box is not painted, with an advisory; give it a larger `background-size` or `no-repeat`.

## Limitations

- An animated GIF shows only its first frame.

## Related

- [background](background.md)
- [linear-gradient()](function-linear-gradient.md)
- [radial-gradient()](function-radial-gradient.md)
- [conic-gradient()](function-conic-gradient.md)
- [repeating-linear-gradient()](function-repeating-linear-gradient.md)
- [repeating-radial-gradient()](function-repeating-radial-gradient.md)
- [repeating-conic-gradient()](function-repeating-conic-gradient.md)
- [mesh-gradient()](function-mesh-gradient.md)
