# @media (any-hover)

> Tests whether any available pointing device can hover over elements.

Source: https://skathi.land/css/media-any-hover/

- Kind: Media feature (Media features)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media/any-hover

## Examples

### Reveal a drag handle on hover

```css
.list-item .drag-handle {
  opacity: 0;
}

@media (any-hover: hover) {
  .list-item:hover .drag-handle {
    opacity: 1;
  }
}
```

## Edge cases

- `(any-hover: hover)` always matches and `(any-hover: none)` never does, since the mouse can always hover.

## Related

- [@media (hover)](media-hover.md)
