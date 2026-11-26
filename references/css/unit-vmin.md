# vmin

> A viewport length unit: 1% of the viewport's smaller dimension.

Source: https://skathi.land/css/unit-vmin/

- Kind: Unit (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/length

## Behavior

- The window is the viewport, so the small (`s`), large (`l`) and dynamic (`d`) variants are equal.

## Examples

### Size an empty-state illustration to fit any window

```css
.empty-state img {
  width: 40vmin;
  height: 40vmin;
}
```

## Edge cases

- Viewport lengths resolve against the main window in every window, popouts included, and `sk dev` warns when a popout is open. `@media` and `env()` answer per window.
