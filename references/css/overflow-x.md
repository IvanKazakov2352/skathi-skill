# overflow-x

> Sets what happens to content that overflows an element's left and right edges.

Source: https://skathi.land/css/overflow-x/

- Kind: Property (Box model and sizing)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/overflow-x

## Behavior

- Values: `visible`, `hidden`, `clip`, `auto`, `scroll`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `hidden` | Supported | 0.2.0 |  |

## Examples

### Scroll a wide table sideways

```css
.table-wrap {
  overflow-x: auto;
  overflow-y: hidden;
}
.table {
  width: 960px;
}
```

## Edge cases

- When only one axis is `visible` or `clip`, it computes to `auto` or `hidden` against the other: `overflow-x: visible; overflow-y: hidden` lets the x axis scroll.

## Related

- [overflow](overflow.md)
- [overflow-y](overflow-y.md)
