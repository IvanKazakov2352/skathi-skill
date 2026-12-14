# height

> Sets the height of an element's box.

Source: https://skathi.land/css/height/

- Kind: Property (Box model and sizing)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/height

## Behavior

- Lengths, percentages, `auto`, `none` and `calc()` are supported. Bare intrinsic sizing keywords are skipped without an advisory.
- Intrinsic sizing keywords are ignored; use flex or grid sizing.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `calc-size()` | Supported | 0.4.0 | Sizes the box from its `auto`, `min-content`, `max-content`, `fit-content` or `content` size; see `calc-size()`. |
| `auto` | Supported | 0.2.0 |  |
| `10px` | Supported | 0.2.0 |  |
| `calc-size(auto, size + 10px)` | Supported | 0.4.0 |  |
| `min-content` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `max-content` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `fit-content` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `stretch` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Give a list row a fixed height

```css
.message-row {
  display: flex;
  align-items: center;
  height: 40px;
}
```

### Make the app shell fill the window

```css
.app-shell {
  height: 100vh;
  display: flex;
  flex-direction: column;
}
.content {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
}
```

### Open a disclosure panel to its content height

```css
:root {
  interpolate-size: allow-keywords;
}
.panel {
  height: 0;
  overflow: hidden;
  transition: height 200ms ease;
}
.panel.open {
  height: auto;
}
```

## Edge cases

- With `aspect-ratio`, a `height` set together with `width` wins: the ratio only fills in the dimension that is `auto`.

## Related

- [width](width.md)
- [min-width](min-width.md)
- [min-height](min-height.md)
- [max-width](max-width.md)
- [max-height](max-height.md)
