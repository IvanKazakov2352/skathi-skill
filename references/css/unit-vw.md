# vw

> A viewport length unit: 1% of the viewport's width.

Source: https://skathi.land/css/unit-vw/

- Kind: Unit (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/length

## Behavior

- The window is the viewport, so the small (`s`), large (`l`) and dynamic (`d`) variants are equal.

## Examples

### Keep a dialog inside the window

```css
.dialog {
  width: 90vw;
  max-width: 560px;
}
```

## Edge cases

- Viewport lengths resolve against the main window in every window, popouts included, and `sk dev` warns when a popout is open. `@media` and `env()` answer per window.
- A resize re-resolves viewport lengths in rules, inline styles and `@keyframes` alike.
