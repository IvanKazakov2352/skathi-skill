# place-content

> Sets `align-content` and `justify-content` in one declaration.

Source: https://skathi.land/css/place-content/

- Kind: Shorthand (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/place-content

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `center` | Supported | 0.2.0 |  |
| `start end` | Supported | 0.2.0 |  |

## Examples

### Instead: center a grid's tracks with the longhands

```css
.color-swatches {
  display: grid;
  grid-template-columns: repeat(6, 24px);
  align-content: center;
  justify-content: center;
}
```

## Edge cases

- A declaration prints an advisory in `sk dev` and changes nothing, and `CSS.supports()` answers `false` for it.

## Related

- [align-content](align-content.md)
- [justify-content](justify-content.md)
