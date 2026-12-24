# mesh-gradient()

> Creates an image from a grid of colored points, joined smoothly in both directions.

Source: https://skathi.land/css/function-mesh-gradient/

- Kind: Function (Backgrounds and borders)
- Status in Skathi: Supported since 0.15.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.15: Arrived in 0.15.0.
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.
- Animates: interpolated.

## Behavior

- Write the number of columns and rows, then a color and an optional position for each point, row by row. A point without a position lies on the even grid.
- Choose `in srgb`, `srgb-linear`, `lab`, `oklab`, `lch`, `oklch`, `hsl` or `hwb`. Polar spaces take `shorter hue`, `longer hue`, `increasing hue` or `decreasing hue`.
- Works in `background`, `background-image`, `mask` and `mask-image`, with their size, position and repeat, and with `background-clip: text`.
- Positions and colors animate in transitions, `@keyframes` and `element.animate()` between grids of the same size.

## Examples

### Fill a hero section with soft color

Moving the middle point bends the colors around it.

```css
.hero {
  border-radius: 24px;
  background: mesh-gradient(3 3 in oklab,
    #0ea5e9 0% 0%,   #6366f1 50% 0%,   #a855f7 100% 0%,
    #22d3ee 0% 50%,  #f472b6 60% 40%,  #fb7185 100% 50%,
    #34d399 0% 100%, #facc15 50% 100%, #f97316 100% 100%);
}
```

### Let the middle of a background drift

The points move without laying the page out again.

```css
@keyframes drift {
  to {
    background-image: mesh-gradient(3 3,
      #0f172a, #1e3a8a, #0f172a,
      #1e3a8a, #38bdf8 70% 65%, #312e81,
      #0f172a, #312e81, #0f172a);
  }
}

.stage {
  background-image: mesh-gradient(3 3,
    #0f172a, #1e3a8a, #0f172a,
    #1e3a8a, #38bdf8 30% 35%, #312e81,
    #0f172a, #312e81, #0f172a);
  animation: drift 8s ease-in-out infinite alternate;
}
```

## Edge cases

- Neighboring cells meet with the same color and the same slope, so no edge shows between them. Two equal neighbors keep a flat color between them.
- The rim of the grid is not pinned to the box. Where outer points move inside, the box shows what is under the gradient; where they move outside, the gradient is cut at the box.
- When a point crosses its neighbor the grid folds over itself. Cells paint row by row, from left to right, so the later cell covers the earlier one.
- Without a method, colors mix in sRGB, or in Oklab when a point uses a modern color such as `oklch()`, as in the other gradients. Keyframes with another color space mix in the space of the later one.
- A percentage is a part of the gradient's box and may lie outside `0%` to `100%`; lengths and `calc()` work too.
- It tiles only when `background-size` gives both axes, as the other gradients do. A size that needs more than 65536 tiles is not painted.
- A transition between grids of different sizes snaps, with an advisory.
- `getComputedStyle()` returns each point's color in the interpolation space, with its position.

## Limitations

- A grid has 2 to 16 columns and rows.

## Related

- [background-image](background-image.md)
- [mask-image](mask-image.md)
- [linear-gradient()](function-linear-gradient.md)
- [radial-gradient()](function-radial-gradient.md)
- [conic-gradient()](function-conic-gradient.md)
- [repeating-linear-gradient()](function-repeating-linear-gradient.md)
- [repeating-radial-gradient()](function-repeating-radial-gradient.md)
- [repeating-conic-gradient()](function-repeating-conic-gradient.md)
