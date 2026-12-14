# overflow-y

> Sets what happens to content that overflows an element's top and bottom edges.

Source: https://skathi.land/css/overflow-y/

- Kind: Property (Box model and sizing)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/overflow-y

## Behavior

- Values: `visible`, `hidden`, `clip`, `auto`, `scroll`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `hidden` | Supported | 0.2.0 |  |

## Examples

### Scroll a sidebar's channel list

```css
.channel-list {
  height: 100%;
  overflow-y: auto;
}
```

## Edge cases

- `overflow-y: auto` alone makes `overflow-x` compute to `auto` too, so a child wider than the box scrolls sideways, by script and by wheel; set `overflow-x: hidden` to stop it.

## Related

- [overflow](overflow.md)
- [overflow-x](overflow-x.md)
