# mask-mode

> Sets whether a mask image uses its alpha channel or its luminance.

Source: https://skathi.land/css/mask-mode/

- Kind: Property (Effects)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/mask-mode

## Behavior

- `match-source` is treated as `alpha`; one mode for all layers.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `alpha` | Supported | 0.2.0 |  |
| `luminance` | Supported | 0.2.0 |  |
| `match-source` | Partial | 0.2.0 | Treated as `alpha`. |

## Examples

### Mask with a black-and-white image

With `luminance`, white keeps the element and black hides it.

```css
.split-preview {
  background: #ef4444;
  mask: linear-gradient(to right, #fff 50%, #000 50%) luminance;
}
```

## Edge cases

- When layers declare different modes, the first layer's mode applies to all of them, with an advisory.

## Limitations

- One mode applies to all the layers.

## Related

- [mask](mask.md)
- [mask-type](mask-type.md)
