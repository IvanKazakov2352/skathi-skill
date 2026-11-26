# min-height

> Sets the smallest height an element's box can shrink to.

Source: https://skathi.land/css/min-height/

- Kind: Property (Box model and sizing)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/min-height

## Behavior

- Lengths, percentages, `auto`, `none` and `calc()` are supported.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `min-content` | Not planned | 0.2.0 | Ignored without an advisory; use flex or grid sizing. |
| `max-content` | Not planned | 0.2.0 | Ignored without an advisory; use flex or grid sizing. |
| `fit-content` | Not planned | 0.2.0 | Ignored without an advisory; use flex or grid sizing. |
| `stretch` | Not planned | 0.2.0 | Ignored without an advisory; use flex or grid sizing. |
| `calc-size()` | Supported | 0.4.0 | Sizes the box from its `auto`, `min-content`, `max-content`, `fit-content` or `content` size; see `calc-size()`. |

## Examples

### Let a list scroll inside a flex column

A flex item does not shrink below its content height on its own, so the list would grow past the panel instead of scrolling.

```css
.panel {
  display: flex;
  flex-direction: column;
  height: 100%;
}
.panel-list {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
}
```

### Reserve space for an empty state

```css
.drop-zone {
  min-height: 160px;
  display: flex;
  align-items: center;
  justify-content: center;
}
```

## Related

- [height](height.md)
- [max-height](max-height.md)
