# border-block

> Sets the borders at the start and end of the block axis.

Source: https://skathi.land/css/border-block/

- Kind: Shorthand (Spacing and logical properties)
- Status in Skathi: Planned
- Platforms: Windows: planned, macOS: planned, Linux: planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/border-block

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `1px solid red` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Examples

### Instead: rule a list section above and below

```css
.list-section {
  border-top: 1px solid #ffffff1a;
  border-bottom: 1px solid #ffffff1a;
}
```

## Edge cases

- A declaration prints an advisory in `sk dev` and changes nothing, and `CSS.supports()` answers `false` for it.

## Instead

Use the physical sides.

## Related

- [border](border.md)
- [border-inline](border-inline.md)
