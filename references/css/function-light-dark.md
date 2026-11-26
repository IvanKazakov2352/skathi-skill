# light-dark()

> Returns one of two colors depending on whether a light or dark color scheme is in use.

Source: https://skathi.land/css/function-light-dark/

- Kind: Function (Color)
- Status in Skathi: Supported since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value/light-dark

## Behavior

- Resolves per element from its used `color-scheme`: the dark color when the scheme lists `dark` and the window theme is dark (`appWindow.theme`, or the system setting under `system`), or when it lists only `dark`.
- Under `color-scheme: normal`, the initial value, it is the light color, as in browsers: declare `color-scheme: light dark` on `:root` to follow the theme.
- Updates live when the theme changes. Works in any color, inside `var()`, `color-mix()`, gradients and shadows.

## Examples

### Theme tokens that follow the window theme

Switching `appWindow.theme` between `light`, `dark` and `system` recolors the panel on the next frame.

```css
:root {
  color-scheme: light dark;
  --surface: light-dark(#ffffff, #161b22);
  --text: light-dark(#1f2328, #e6edf3);
}

.panel {
  background-color: var(--surface);
  color: var(--text);
}
```

### Keep one region light in a dark app

```css
.preview {
  color-scheme: light;
  background-color: light-dark(white, black);
}
```

## Edge cases

- A custom property holding `light-dark()` resolves where it is used: `--surface` above takes the scheme of each element that reads it.
- Without a `color-scheme` that lists `dark`, it is always the light color.
- `getComputedStyle(el).color` reports the color in use, such as `rgb(230, 237, 243)` under a dark theme.

## Limitations

- In `@keyframes`, the light color is used.

## Related

- [@media (prefers-color-scheme)](media-prefers-color-scheme.md)
- [color-scheme](color-scheme.md)
