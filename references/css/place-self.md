# place-self

> Sets `align-self` and `justify-self` in one declaration.

Source: https://skathi.land/css/place-self/

- Kind: Shorthand (Layout)
- Status in Skathi: Planned
- Platforms: Windows: planned, macOS: planned, Linux: planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/place-self

## Behavior

- Use the `align-*` / `justify-*` longhands.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `center` | Unsupported |  | Not applied by the app stylesheet mapper. |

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

## Instead

Use the `align-*` / `justify-*` longhands.

## Related

- [align-self](align-self.md)
- [justify-self](justify-self.md)
