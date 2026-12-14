# flex-basis

> Sets the starting size of a flex item before free space is distributed.

Source: https://skathi.land/css/flex-basis/

- Kind: Property (Layout)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/flex-basis

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `content` | Not planned | 0.2.0 |  |
| `min-content` | Not planned | 0.2.0 |  |
| `calc-size()` | Supported | 0.4.0 | Starts from the item's measured size, such as `calc-size(content, size * 2)`. |
| `auto` | Supported | 0.2.0 |  |
| `10px` | Supported | 0.2.0 |  |
| `calc-size(content, size * 2)` | Supported | 0.4.0 |  |

## Examples

### Give tabs equal widths regardless of their labels

```css
.tabs {
  display: flex;
}
.tab {
  flex-grow: 1;
  flex-basis: 0;
}
```

### Wrap cards at a preferred width

```css
.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}
.card {
  flex-grow: 1;
  flex-basis: 220px;
}
```

## Edge cases

- A percentage basis in a flex column whose height is `auto` sizes the item to its content, even over a declared `height`.

## Related

- [flex](flex.md)
- [flex-grow](flex-grow.md)
- [flex-shrink](flex-shrink.md)
