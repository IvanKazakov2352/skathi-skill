# text-indent

> Offsets the first line of a block by a length or a percentage. Negative values move it outside the starting edge.

Source: https://skathi.land/css/text-indent/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-indent

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0` | Supported | 0.2.0 |  |
| `-2px` | Supported | 0.2.0 |  |
| `10%` | Supported | 0.2.0 |  |

## Examples

### Instead: indent a quoted reply

```css
.quoted-reply {
  padding-left: 12px;
  border-left: 3px solid #d0d7de;
  color: #656d76;
}
```

## Edge cases

- `text-indent: 0` is accepted without an advisory; any other value logs one.
