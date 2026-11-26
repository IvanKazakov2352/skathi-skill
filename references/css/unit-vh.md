# vh

> A viewport length unit: 1% of the viewport's height.

Source: https://skathi.land/css/unit-vh/

- Kind: Unit (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/length

## Behavior

- The window is the viewport, so the small (`s`), large (`l`) and dynamic (`d`) variants are equal.

## Examples

### Let a dialog scroll instead of overflowing the window

```css
.dialog-body {
  max-height: calc(85vh - 80px);
  overflow-y: auto;
}
```

## Edge cases

- Viewport lengths resolve against the main window in every window, popouts included, and `sk dev` warns when a popout is open. `@media` and `env()` answer per window.
- A resize re-resolves viewport lengths in rules, inline styles and `@keyframes` alike.
