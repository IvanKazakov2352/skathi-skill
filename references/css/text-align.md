# text-align

> Sets the horizontal alignment of the lines of text in a block.

Source: https://skathi.land/css/text-align/

- Kind: Property (Typography and text)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-align

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `left` | Supported | 0.2.0 |  |
| `right` | Supported | 0.2.0 |  |
| `center` | Supported | 0.2.0 |  |
| `start` | Supported | 0.2.0 |  |
| `end` | Supported | 0.2.0 |  |
| `justify` | Not planned | 0.2.0 |  |

## Examples

### Right-align the amounts column of a table

```css
.amount {
  text-align: end;
  font-variant-numeric: tabular-nums;
}

.empty-state {
  text-align: center;
}
```

## Edge cases

- `start` is `left` and `end` is `right`, since text is always left-to-right.
- `justify` logs an advisory, and the text keeps the alignment it inherited.

## Related

- [text-align-last](text-align-last.md)
- [text-justify](text-justify.md)
