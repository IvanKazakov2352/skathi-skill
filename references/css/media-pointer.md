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

- The mouse is the primary pointer while one is present, as in Chrome, so `(pointer: fine)` matches on a touch laptop. Test `any-pointer` to detect a touch screen there.
- On Windows, a device used as a tablet has only a coarse pointer and no hover, as in Chrome: it has touch, is not docked, can rotate, and is a slate or a convertible in slate mode. Otherwise Windows nearly always reports a mouse, so a mouse-less desktop kiosk still reads `(pointer: fine)`.
- Under Wayland a seat with touch and no pointer capability makes `(pointer: coarse)` match; with neither, `(pointer: none)` matches.
- On macOS the pointer is always fine and hovers: `pointer`, `any-pointer`, `hover` and `any-hover` match `fine` and `hover`, never `coarse` or `none`. Macs have no touch screens, and a touch display's driver gives macOS mouse input.
- A pen digitizer counts as neither: a pen tablet alone does not make `coarse` match.
- The answer follows devices plugged in or removed and, on Windows, docking and slate-mode changes; `matchMedia` listeners hear about it.
- An unknown value drops the whole `@media` block with an advisory.

## Related

- [@media (any-pointer)](media-any-pointer.md)
- [@media (hover)](media-hover.md)
