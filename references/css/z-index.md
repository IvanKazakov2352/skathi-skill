# z-index

> Sets the stacking order of positioned elements and flex or grid items.

Source: https://skathi.land/css/z-index/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/z-index

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `10` | Supported | 0.2.0 |  |

## Examples

### Raise an open dropdown over the content below it

```css
.select {
  position: relative;
}
.select-options {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  z-index: 10;
}
```

### Raise the selected card in an overlapping row

A flex or grid item takes `z-index` without a `position`.

```css
.cards {
  display: flex;
}
.card {
  margin-left: -12px;
}
.card.selected {
  z-index: 1;
}
```

## Edge cases

- On a non-positioned box in a block container, `z-index` is ignored.
- `z-index: 0` opens a stacking context; `auto` does not, so a child's own `z-index` then stacks against the rest of the page.
- A negative `z-index` paints over its stacking context's background and under its in-flow content.
- `opacity` below `1` opens a stacking context, so a `z-index: 100` child stays under a later sibling with `z-index: 10`.

## Related

- [position](position.md)
