# @media (width)

> Tests the width of the viewport.

Source: https://skathi.land/css/media-width/

- Kind: Media feature (Media features)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media/width

## Examples

### Collapse the sidebar in a narrow window

```css
.layout {
  display: grid;
  grid-template-columns: 240px 1fr;
}

@media (max-width: 720px) {
  .layout {
    grid-template-columns: 1fr;
  }
  .sidebar {
    display: none;
  }
}
```

### Follow the same breakpoint from script

```ts
const narrow = matchMedia("(max-width: 720px)");

function applyLayout(isNarrow: boolean) {
  sidebar.collapsed = isNarrow;
}

applyLayout(narrow.matches);
narrow.addEventListener("change", (event) => applyLayout(event.matches));
```

## Edge cases

- `width` is the window's content width, the same number as `innerWidth`.
- `max-width` is inclusive: `(max-width: 720px)` and `(min-width: 720px)` both match a 720px window. Write `(width < 720px)` to split cleanly.
- `(width: 800px)` tests for exactly 800px. The bare `(width)` always matches.
- In a popout, `@media` rules answer for the popout's own size, but `matchMedia()` always answers for the main window, even from code that renders into the popout.

## Limitations

- Only absolute lengths (`px`, `in`, `cm`, `mm`, `Q`, `pt`, `pc`) work; an `em` length drops the whole `@media` block.

## Related

- [@media (height)](media-height.md)
- [Range syntax](media-range-syntax.md)
- [@media](at-media.md)
