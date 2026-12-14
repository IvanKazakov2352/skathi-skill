# border-start-start-radius

> Rounds the corner where the block-start and inline-start edges meet.

Source: https://skathi.land/css/border-start-start-radius/

- Kind: Property (Spacing and logical properties)
- Status in Skathi: Planned
- Platforms: Windows: planned, macOS: planned, Linux: planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/border-start-start-radius

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `4px` | Unsupported |  | Not applied by the app stylesheet mapper. |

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

## Instead

Use the physical sides.

## Related

- [border-radius](border-radius.md)
