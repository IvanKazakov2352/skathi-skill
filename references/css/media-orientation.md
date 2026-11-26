# @media (orientation)

> Tests whether the viewport is in portrait or landscape orientation.

Source: https://skathi.land/css/media-orientation/

- Kind: Media feature (Media features)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media/orientation

## Examples

### Instead: stack panels in a tall, narrow window

```css
@media (max-width: 700px) and (min-height: 700px) {
  .split {
    flex-direction: column;
  }
}
```

## Edge cases

- `matchMedia("(orientation: landscape)").matches` is `false`, with an advisory.

## Instead

Use viewport width and height breakpoints, or test a size container with `@container (orientation: landscape)`.

## Related

- [@media (width)](media-width.md)
- [@media (height)](media-height.md)
- [@container](at-container.md)
