# font-kerning

> Turns the font's kerning on or off.

Source: https://skathi.land/css/font-kerning/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-kerning

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `auto` | Supported | 0.2.0 |  |

## Examples

### Disable kerning in a letter-spaced caption

```css
.section-caption {
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-kerning: none;
}
```

## Edge cases

- `none` sends `kern` off to the shaper. `auto` and `normal` set nothing, so they cannot undo `none` from an earlier rule.

## Related

- [font-feature-settings](font-feature-settings.md)
