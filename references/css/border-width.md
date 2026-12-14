# border-width

> Sets the width of an element's border.

Source: https://skathi.land/css/border-width/

- Kind: Shorthand (Backgrounds and borders)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/border-width

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0` | Supported | 0.2.0 |  |
| `2px` | Supported | 0.2.0 |  |

## Examples

### Thicken an input's bottom edge on focus

```css
.field {
  border: 0 solid #3f3f46;
  border-bottom-width: 1px;
  transition: border-bottom-width 120ms ease;
}
.field:focus-visible {
  border-bottom-width: 2px;
  border-color: #3b82f6;
}
```

## Edge cases

- `thin`, `medium` and `thick` are `1px`, `3px` and `5px`.

## Related

- [border](border.md)
