# @media (aspect-ratio)

> Tests the width-to-height ratio of the viewport.

Source: https://skathi.land/css/media-aspect-ratio/

- Kind: Media feature (Media features)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media/aspect-ratio

## Behavior

- The viewport query drops the `@media` block. The `aspect-ratio` property sizes an element, and `@container (aspect-ratio > 1/1)` tests an ancestor with `container-type: size`.

## Examples

### Instead: hide a side panel in a wide but short window

```css
@media (min-width: 1200px) and (max-height: 600px) {
  .side-panel {
    display: none;
  }
}
```

## Edge cases

- `matchMedia("(aspect-ratio: 16/9)").matches` is `false`, with an advisory.

## Instead

For an exact window ratio, compare `innerWidth` and `innerHeight` on resize.

## Related

- [aspect-ratio](aspect-ratio.md)
- [@container](at-container.md)
- [@media (width)](media-width.md)
- [@media (height)](media-height.md)
