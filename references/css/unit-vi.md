# vi

> A viewport length unit: 1% of the viewport's size along the inline axis.

Source: https://skathi.land/css/unit-vi/

- Kind: Unit (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/length

## Behavior

- The window is the viewport, so the small (`s`), large (`l`) and dynamic (`d`) variants are equal.

## Examples

### Size a sidebar to a share of the window

```css
.sidebar {
  width: 24vi;
  min-width: 200px;
}
```

## Edge cases

- `vi` always resolves against the window width, like `vw`, whatever the `writing-mode`.
- Viewport lengths resolve against the main window in every window, popouts included, and `sk dev` warns when a popout is open. `@media` and `env()` answer per window.
