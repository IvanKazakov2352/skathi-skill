# place-self

> Sets `align-self` and `justify-self` in one declaration.

Source: https://skathi.land/css/place-self/

- Kind: Shorthand (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/place-self

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `center` | Supported | 0.2.0 |  |
| `auto end` | Supported | 0.2.0 |  |

## Examples

### Instead: center one grid item with the longhands

```css
.dashboard .clock {
  align-self: center;
  justify-self: center;
}
```

## Edge cases

- A declaration prints an advisory in `sk dev` and changes nothing, and `CSS.supports()` answers `false` for it.

## Related

- [align-self](align-self.md)
- [justify-self](justify-self.md)
