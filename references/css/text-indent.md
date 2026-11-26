# text-indent

> Accepts a zero indent. The first line starts at the block's edge.

Source: https://skathi.land/css/text-indent/

- Kind: Property (Typography and text)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-indent

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0` | Supported | 0.2.0 | Text starts at the edge of the block. |
| `nonzero indent` | Not planned | 0.2.0 |  |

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

## Instead

`padding-left` indents the whole block.
