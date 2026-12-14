# color-scheme

> Declares which color schemes, light or dark, an element can be rendered in.

Source: https://skathi.land/css/color-scheme/

- Kind: Property (Color)
- Status in Skathi: Supported since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/color-scheme

## Behavior

- Inherited: set it on `:root` for the whole app, or on any element for its subtree.
- Drives `light-dark()` and the controls Skathi draws: checkboxes, radio buttons, range inputs, color inputs, the file input's button and the `<select>` popup take dark colors under a dark scheme.
- Under `normal`, those controls keep their defaults: the `<select>` popup follows the window theme and the others are light.
- `getComputedStyle(el).colorScheme` reads the computed value.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported | 0.4.0 | Light. |
| `light` | Supported | 0.4.0 |  |
| `dark` | Supported | 0.4.0 |  |
| `light dark` | Supported | 0.4.0 | Follows the window theme. |
| `only` | Supported | 0.4.0 | Accepted; Skathi never forces colors, so it changes nothing. |
| `only dark` | Supported | 0.4.0 |  |

## Examples

### Dark form controls in a dark panel

Checkboxes, radio buttons, range and color inputs inside the panel draw their dark colors.

```css
.settings-panel {
  color-scheme: dark;
  accent-color: #58a6ff;
}
```

## Edge cases

- `light dark` and `dark light` behave the same: the window theme picks between them.
- `only dark` reads back from `getComputedStyle()` as `dark only`.

## Limitations

- Scrollbars and text inputs take their colors from the text color, not from the scheme.
- The window's background and title bar follow `appWindow.theme`, not `color-scheme`.

## Related

- [light-dark()](function-light-dark.md)
- [@media (prefers-color-scheme)](media-prefers-color-scheme.md)
