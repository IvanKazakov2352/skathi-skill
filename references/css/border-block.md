# border-block

> Sets the borders at the start and end of the block axis.

Source: https://skathi.land/css/border-block/

- Kind: Shorthand (Spacing and logical properties)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/border-block

## Behavior

- Logical sides follow horizontal left-to-right layout. The border style applies to the whole box.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `1px solid red` | Supported | 0.2.0 |  |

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

## Related

- [border](border.md)
- [border-inline](border-inline.md)
