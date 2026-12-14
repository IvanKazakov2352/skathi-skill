# border-inline

> Sets the borders at the start and end of the inline axis.

Source: https://skathi.land/css/border-inline/

- Kind: Shorthand (Spacing and logical properties)
- Status in Skathi: Planned
- Platforms: Windows: planned, macOS: planned, Linux: planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/border-inline

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `1px solid red` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Examples

### Instead: draw dividers on a tab's left and right sides

```css
.tab {
  border-left: 1px solid #ffffff1a;
  border-right: 1px solid #ffffff1a;
}
```

## Edge cases

- A declaration prints an advisory in `sk dev` and changes nothing, and `CSS.supports()` answers `false` for it.

## Instead

Use the physical sides.

## Related

- [border](border.md)
- [border-block](border-block.md)
