# @media (pointer)

> Tests the accuracy of the primary pointing device.

Source: https://skathi.land/css/media-pointer/

- Kind: Media feature (Media features)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media/pointer

## Examples

### Show row actions on hover for a mouse

```css
@media (pointer: fine) {
  .row .row-actions {
    opacity: 0;
  }
  .row:hover .row-actions {
    opacity: 1;
  }
}
```

## Edge cases

- The primary pointer of a desktop window is the mouse, so `(pointer: fine)` always matches, even on a touch laptop.
- `(pointer: coarse)` and `(pointer: none)` never match. Test `any-pointer` to detect a touch screen.
- An unknown value drops the whole `@media` block with an advisory.

## Related

- [@media (any-pointer)](media-any-pointer.md)
- [@media (hover)](media-hover.md)
