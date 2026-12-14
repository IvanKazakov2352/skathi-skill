# background-position-y

> Sets the vertical starting position of background images.

Source: https://skathi.land/css/background-position-y/

- Kind: Property (Backgrounds and borders)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/background-position-y

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `center` | Supported | 0.2.0 |  |
| `10px` | Supported | 0.2.0 |  |

## Examples

### Swap a toggle's icon from a vertical sprite

```css
.mute-toggle {
  width: 20px;
  height: 20px;
  background-image: url("sprites/mute.svg");
  background-size: 20px 40px;
  background-position-y: 0;
}
.mute-toggle.muted {
  background-position-y: -20px;
}
```

## Limitations

- An offset from the right or bottom edge (`right 10px`) sits flush against that edge.

## Instead

Use `left` / `top` offsets or a percentage.

## Related

- [background-position](background-position.md)
- [background-position-x](background-position-x.md)
- [background](background.md)
