# background-position-x

> Sets the horizontal starting position of background images.

Source: https://skathi.land/css/background-position-x/

- Kind: Property (Backgrounds and borders)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/background-position-x

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `center` | Supported | 0.2.0 |  |
| `10px` | Supported | 0.2.0 |  |

## Examples

### Step through sprite frames horizontally

```css
.loader-frame {
  width: 32px;
  height: 32px;
  background-image: url("sprites/loader.png");
  background-size: 256px 32px;
  background-position-x: 0;
}
.loader-frame.step-2 {
  background-position-x: -32px;
}
```

## Limitations

- An offset from the right or bottom edge (`right 10px`) sits flush against that edge.

## Instead

Use `left` / `top` offsets or a percentage.

## Related

- [background-position](background-position.md)
- [background-position-y](background-position-y.md)
- [background](background.md)
