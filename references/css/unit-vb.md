# vb

> A viewport length unit: 1% of the viewport's size along the block axis.

Source: https://skathi.land/css/unit-vb/

- Kind: Unit (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/length

## Behavior

- The window is the viewport, so the small (`s`), large (`l`) and dynamic (`d`) variants are equal.

## Examples

### Cap a preview to a share of the window height

```css
.preview {
  max-height: 60vb;
  overflow-y: auto;
}
```

## Edge cases

- `vb` always resolves against the window height, like `vh`, whatever the `writing-mode`.
- Viewport lengths resolve against the main window in every window, popouts included, and `sk dev` warns when a popout is open. `@media` and `env()` answer per window.
