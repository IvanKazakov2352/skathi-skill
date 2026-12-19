# min-height

> Sets the smallest height an element's box can shrink to.

Source: https://skathi.land/css/min-height/

- Kind: Property (Box model and sizing)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/min-height

## Behavior

- Lengths, percentages, `auto`, `none` and `calc()` are supported. Use `min-content`, `max-content` or `fit-content` to size the box from its contents.
- The stretch sizing keyword is not supported. Use 100% and account for margins separately.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `min-content` | Supported | 0.2.0 |  |
| `max-content` | Supported | 0.2.0 |  |
| `fit-content` | Supported | 0.2.0 |  |
| `calc-size()` | Supported | 0.4.0 | Sizes the box from its `auto`, `min-content`, `max-content`, `fit-content` or `content` size; see `calc-size()`. |
| `auto` | Supported | 0.2.0 |  |
| `10px` | Supported | 0.2.0 |  |
| `calc-size(min-content, size)` | Supported | 0.4.0 |  |
| `stretch` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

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
