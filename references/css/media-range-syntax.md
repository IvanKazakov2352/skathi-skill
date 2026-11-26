# Range syntax

> Writes a media query as a comparison, such as `(400px <= width < 800px)`.

Source: https://skathi.land/css/media-range-syntax/

- Kind: Feature (Media features)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media

## Examples

### Give a medium window a two-column layout

Each boundary belongs to exactly one block, which `min-width` and `max-width` cannot express.

```css
.cards {
  display: grid;
  grid-template-columns: 1fr;
}

@media (600px <= width < 1000px) {
  .cards {
    grid-template-columns: 1fr 1fr;
  }
}

@media (width >= 1000px) {
  .cards {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

## Edge cases

- `<` and `>` exclude the boundary: `(400px < width < 800px)` matches neither 400px nor 800px.
- The range syntax also works on `resolution`, for example `(1dppx < resolution < 3dppx)`.

## Limitations

- Only absolute lengths (`px`, `in`, `cm`, `mm`, `Q`, `pt`, `pc`) work; an `em` length drops the whole `@media` block.

## Related

- [@media (width)](media-width.md)
- [@media (height)](media-height.md)
