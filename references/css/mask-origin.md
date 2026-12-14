# mask-origin

> Sets the box mask images are positioned from.

Source: https://skathi.land/css/mask-origin/

- Kind: Property (Effects)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/mask-origin

## Behavior

- Only `border-box`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `border-box` | Supported | 0.2.0 |  |
| `content-box` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Cut a notch for a status dot out of a bordered avatar

The notch's position counts from the outer edge of the border, which is the only box Skathi lays a mask out from.

```css
.avatar.with-status {
  border: 2px solid #18181b;
  border-radius: 50%;
  mask-image: radial-gradient(circle at 85% 85%, transparent 7px, #000 7.5px);
  mask-origin: border-box;
}
```

## Edge cases

- A value other than `border-box` prints an advisory and the mask is laid out at the border box, except in the gradient-border ring.

## Limitations

- Only `border-box` is supported.

## Related

- [mask](mask.md)
- [mask-clip](mask-clip.md)
