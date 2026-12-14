# background-repeat

> Sets how background images repeat.

Source: https://skathi.land/css/background-repeat/

- Kind: Property (Backgrounds and borders)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/background-repeat

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `space` | Partial | 0.2.0 | Repeats as `repeat`. |
| `round` | Partial | 0.2.0 | Repeats as `repeat`. |
| `repeat` | Supported | 0.2.0 |  |
| `no-repeat` | Supported | 0.2.0 |  |

## Examples

### Repeat a divider pattern along one axis

```css
.section-divider {
  height: 8px;
  background-image: url("patterns/wave.svg");
  background-size: 24px 8px;
  background-repeat: repeat-x;
}
```

### Place one watermark in a corner

```css
.document {
  background-image: url("brand/watermark.svg");
  background-position: 100% 100%;
  background-size: 96px 96px;
  background-repeat: no-repeat;
}
```

## Edge cases

- On a gradient layer, `background-repeat` takes effect only when `background-size` gives both axes; otherwise the gradient fills the box once.

## Related

- [background](background.md)
