# background-position

> Sets the starting position of background images.

Source: https://skathi.land/css/background-position/

- Kind: Shorthand (Backgrounds and borders)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/background-position

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `center` | Supported | 0.2.0 |  |
| `10px 20%` | Supported | 0.2.0 |  |

## Examples

### Show one cell of a sprite sheet

A percentage aligns the same point of the image and the box, so `33.333%` picks the second of four cells.

```css
.flag {
  width: 24px;
  height: 16px;
  background-image: url("sprites/flags.png");
  background-size: 400% 100%;
  background-repeat: no-repeat;
}
.flag.de {
  background-position: 33.333% 0;
}
```

### Offset a pattern from the top-left corner

```css
.sprite-icon {
  width: 20px;
  height: 20px;
  background-image: url("sprites/toolbar.svg");
  background-size: 40px 20px;
  background-position: -20px 0;
}
```

## Edge cases

- `right 10%` and `bottom 10%` are exact: a percentage from the far edge is read as `90%`.
- `center` is `50%` on that axis.

## Limitations

- An offset from the right or bottom edge (`right 10px`) sits flush against that edge.

## Instead

Use `left` / `top` offsets or a percentage.

## Related

- [background-position-x](background-position-x.md)
- [background-position-y](background-position-y.md)
- [background](background.md)
