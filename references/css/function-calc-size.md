# calc-size()

> Performs calculations on intrinsic sizes such as `auto` or `fit-content`.

Source: https://skathi.land/css/function-calc-size/

- Kind: Function (Values and units)
- Status in Skathi: Supported since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Experimental on the web.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/calc-size

## Behavior

- Works in `width`, `height`, their `min-*` and `max-*`, the logical sizes and `flex-basis`: `calc-size(auto, size + 20px)`, `calc-size(fit-content, size * .5)`.
- The basis is `auto`, `min-content`, `max-content`, `fit-content`, `content` (in `flex-basis`), `any`, a length or percentage, or another `calc-size()`. Layout measures the box at its basis and `size` is that measured size.
- Interpolates with lengths and with another `calc-size()` of the same basis, so `height: 0` to `calc-size(auto, size)` transitions; `interpolate-size: allow-keywords` does the same for `auto`.

## Limitations

- The calculation is linear in `size`: `min()`, `max()`, `clamp()` and the stepped functions around `size`, and a percentage multiplied by `size`, make the declaration invalid.
- A box is measured with every other `calc-size()` box in the same layout at its basis, so a `calc-size()` box inside another sees its parent's basis size.
- `stretch` is not a basis.

## Related

- [calc()](function-calc.md)
- [interpolate-size](interpolate-size.md)
- [width](width.md)
- [height](height.md)
- [flex-basis](flex-basis.md)
