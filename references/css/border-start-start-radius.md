# border-start-start-radius

> Rounds the start-start corner in horizontal left-to-right layout.

Source: https://skathi.land/css/border-start-start-radius/

- Kind: Property (Spacing and logical properties)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/border-start-start-radius

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `4px` | Supported | 0.2.0 |  |

## Examples

### Instead: round a chat bubble's top-left corner

```css
.bubble.theirs {
  border-radius: 12px;
  border-top-left-radius: 4px;
}
```

## Edge cases

- A declaration prints an advisory in `sk dev` and changes nothing, and `CSS.supports()` answers `false` for it.

## Related

- [border-radius](border-radius.md)
