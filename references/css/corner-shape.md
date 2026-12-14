# corner-shape

> Sets the shape of rounded corners, such as bevel, scoop or squircle.

Source: https://skathi.land/css/corner-shape/

- Kind: Shorthand (Backgrounds and borders)
- Status in Skathi: Partial since 0.4.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/corner-shape

## Behavior

- All six keywords and `superellipse()` with a number, `infinity` or `-infinity` are supported, on the shorthand, the corner longhands and the side shorthands.
- Shapes interpolate along the curve's half corner, as browsers do.
- The `corner` and `corner-top-left`-style shorthands that set radius and shape together are not supported, as in browsers.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `round` | Supported | 0.4.0 |  |
| `squircle` | Supported | 0.4.0 |  |
| `bevel scoop` | Supported | 0.4.0 |  |
| `notch square round superellipse(0.5)` | Supported | 0.4.0 |  |
| `superellipse(infinity)` | Supported | 0.4.0 |  |

## Examples

### Give a tag a cut-corner look and morph it on hover

The border, background and overflow clip all follow the shape.

```css
.tag {
  padding: 4px 12px;
  border-radius: 8px;
  corner-shape: bevel;
  background: #2563eb;
  transition: corner-shape 200ms ease;
}
.tag:hover {
  corner-shape: squircle;
}
```

## Edge cases

- Without a `border-radius` the corner has no area, so `corner-shape` changes nothing.
- `square` looks like `border-radius: 0` but animates smoothly to and from the other shapes.
- `corner-shape: inherit` takes the parent's shapes, as `border-radius: inherit` takes its radii.

## Limitations

- Corners stay circular: an elliptical radius is drawn as a circle of the smaller radius, capped at half the box's shorter side. The cap also keeps opposite concave corners from overlapping.
- A blurred `box-shadow` around a shaped corner is approximated. It is exact for straight edges and round corners.
- Between `scoop` and `bevel` (`superellipse()` from -1 to 0), the inner border edge and the overflow clip approximate the curve with a superellipse.
- Dashed borders space their dashes along an estimated length of a shaped corner.
- `<img>`, `<video>` and other replaced content are clipped with the same shape at the padding box's radius.
- A `--shading` effect that draws its element's content clips that content to round corners under a shaped `overflow` ancestor.
- The flow-relative longhands are mapped left-to-right, top-to-bottom.

## Related

- [border-radius](border-radius.md)
