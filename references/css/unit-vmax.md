# vmax

> A viewport length unit: 1% of the viewport's larger dimension.

Source: https://skathi.land/css/unit-vmax/

- Kind: Unit (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/length

## Behavior

- The window is the viewport, so the small (`s`), large (`l`) and dynamic (`d`) variants are equal.

## Examples

### Cover the window with a background glow

```css
.backdrop-glow {
  position: absolute;
  width: 120vmax;
  height: 120vmax;
  border-radius: 50%;
  background: radial-gradient(#7aa2ff33, transparent 70%);
}
```

## Edge cases

- Viewport lengths resolve against the main window in every window, popouts included, and `sk dev` warns when a popout is open. `@media` and `env()` answer per window.
