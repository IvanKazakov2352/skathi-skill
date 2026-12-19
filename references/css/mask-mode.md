# mask-mode

> Sets whether a mask image uses its alpha channel or its luminance.

Source: https://skathi.land/css/mask-mode/

- Kind: Property (Effects)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/mask-mode

## Behavior

- A short list of modes repeats across the mask images.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `alpha` | Supported | 0.2.0 |  |
| `luminance` | Supported | 0.2.0 |  |
| `match-source` | Supported | 0.2.0 | Uses alpha for CSS image sources. |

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

## Related

- [mask](mask.md)
- [mask-type](mask-type.md)
