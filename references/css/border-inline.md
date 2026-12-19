# border-inline

> Sets the borders at the start and end of the inline axis.

Source: https://skathi.land/css/border-inline/

- Kind: Shorthand (Spacing and logical properties)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/border-inline

## Behavior

- Logical sides follow horizontal left-to-right layout. The border style applies to the whole box.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `1px solid red` | Supported | 0.2.0 |  |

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

## Related

- [border](border.md)
- [border-block](border-block.md)
