# contain

> Isolates an element's layout, paint or size from the rest of the page, for performance.

Source: https://skathi.land/css/contain/

- Kind: Property (Containment and hints)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/contain

## Behavior

- Size containment sizes the box from its own `width`, `height`, `min-*` and `max-*`, its padding and border, and what its parent gives it (a stretched block or a flex item that grows), never from its content.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `layout` | Supported | 0.2.0 | Contains `position: fixed` descendants. |
| `paint` | Supported | 0.2.0 | Clips. |
| `content` | Supported | 0.2.0 | Clips. |
| `strict` | Supported | 0.4.0 | Clips, and sizes the box as if it were empty. |
| `size` | Supported | 0.4.0 | Sizes the box as if it were empty on both axes. |
| `inline-size` | Supported | 0.4.0 | Sizes the box's width as if it were empty. |
| `none` | Supported | 0.2.0 |  |

## Examples

### Keep a widget's overflowing content inside its tile

Content that spills past the tile is clipped at its edges, as `overflow: clip` would.

```css
.dashboard-tile {
  width: 280px;
  height: 160px;
  contain: paint;
}
```

### Contain a fixed-size sparkline

Give the box an explicit width and height: under `strict` its content does not size it.

```css
.sparkline {
  width: 120px;
  height: 32px;
  contain: strict;
}
```

## Edge cases

- `contain: paint` turns an axis with `overflow: visible` into `clip`; an axis already `auto` or `scroll` keeps scrolling.
- `layout` and `style` are accepted and change nothing visible.
- An unknown keyword drops the whole declaration with an advisory.

## Limitations

- `getComputedStyle()` reads `contain` as `none`.

## Related

- [content-visibility](content-visibility.md)
- [container-type](container-type.md)
