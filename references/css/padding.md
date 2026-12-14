# padding

> Sets the space between an element's content and its border, on all four sides or each side.

Source: https://skathi.land/css/padding/

- Kind: Shorthand (Spacing and logical properties)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/padding

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0` | Supported | 0.2.0 |  |
| `10px 20px` | Supported | 0.2.0 |  |

## Examples

### Give a button room around its label

```css
.button {
  padding: 6px 12px;
  border-radius: 6px;
}
```

### Scale a badge's padding with its text

The `em` padding follows each badge's own `font-size`, so `.large` grows its padding too.

```css
.badge {
  font-size: 11px;
  padding: 0.2em 0.6em;
  border-radius: 9999px;
}
.badge.large {
  font-size: 14px;
}
```

## Edge cases

- A percentage resolves against the containing block's width, for `padding-top` and `padding-bottom` too.
- `em` resolves against the element's own `font-size`, and a `:hover` rule that changes `font-size` also changes the `em` padding of the base rule.

## Related

- [padding-inline](padding-inline.md)
- [padding-block](padding-block.md)
- [margin](margin.md)
