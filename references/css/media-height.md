# @media (height)

> Tests the height of the viewport.

Source: https://skathi.land/css/media-height/

- Kind: Media feature (Media features)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media/height

## Examples

### Drop a decorative header in a short window

```css
.hero {
  height: 160px;
}

@media (max-height: 480px) {
  .hero {
    display: none;
  }
}
```

## Edge cases

- `height` is the window's content height, the same number as `innerHeight`.
- `max-height` is inclusive: at exactly 480px both `(max-height: 480px)` and `(min-height: 480px)` match.
- In a popout, `@media` rules answer for the popout's own height; `matchMedia()` answers for the main window.

## Limitations

- Only absolute lengths (`px`, `in`, `cm`, `mm`, `Q`, `pt`, `pc`) work; an `em` length drops the whole `@media` block.

## Related

- [@media (width)](media-width.md)
- [Range syntax](media-range-syntax.md)
- [@media](at-media.md)
