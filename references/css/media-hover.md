# @media (hover)

> Tests whether the primary pointing device can hover over elements.

Source: https://skathi.land/css/media-hover/

- Kind: Media feature (Media features)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media/hover

## Examples

### Show a tooltip on hover

```css
.icon-button .tooltip {
  opacity: 0;
  transition: opacity 120ms ease;
}

@media (hover: hover) {
  .icon-button:hover .tooltip {
    opacity: 1;
  }
}
```

## Edge cases

- `(hover: hover)` matches while a mouse is present, and on Windows not while the device is used as a tablet (see `pointer`). A finger never hovers, so otherwise `(hover: none)` matches, even on digitizers that sense a finger above the glass.
- An unknown value such as `(hover: sometimes)` drops the whole `@media` block with an advisory.

## Related

- [@media (any-hover)](media-any-hover.md)
- [@media (pointer)](media-pointer.md)
