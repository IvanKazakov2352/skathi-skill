# aspect-ratio

> Sets a preferred width-to-height ratio for an element's box.

Source: https://skathi.land/css/aspect-ratio/

- Kind: Property (Box model and sizing)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/aspect-ratio

## Behavior

- A `min-*` or `max-*` size on one axis is carried through the ratio to the other, as in browsers.
- An `<img>` with a relative width, such as `width: 100%`, takes its height from the ratio.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `<ratio>` | Supported | 0.2.0 | A number or a pair such as `16 / 9` sets the preferred ratio when a dimension is automatic. |
| `auto` | Supported | 0.4.0 | Undoes an earlier ratio; a replaced element keeps its natural ratio. |
| `auto <ratio>` | Supported | 0.4.0 | `<img>`, `<video>`, `<canvas>` and Lottie stickers keep their natural ratio; any other box takes the ratio. |
| `1 / 1` | Supported | 0.2.0 |  |
| `1.5` | Supported | 0.2.0 |  |
| `auto 16 / 9` | Supported | 0.2.0 |  |

## Examples

### Keep video thumbnails at 16:9 in a grid

```css
.thumbnail {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
  border-radius: 8px;
}
```

### Draw a square avatar from its width alone

```css
.avatar {
  width: 36px;
  aspect-ratio: 1;
  border-radius: 50%;
  flex-shrink: 0;
}
```

## Edge cases

- The ratio fills in only the dimension that is `auto`: with both `width` and `height` set, it is ignored.
- A single number is a ratio over `1`, so `aspect-ratio: 1.5` is `3 / 2`.
- With `max-width: 200px` and a ratio of `2`, a block that would stretch to 400px is 200 × 100: the limit carries through the ratio.
- A transition between two ratios interpolates them on a log scale, as browsers do; to or from `auto` it snaps.

## Related

- [width](width.md)
- [height](height.md)
- [@container](at-container.md)
- [@media (aspect-ratio)](media-aspect-ratio.md)
