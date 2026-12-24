# backdrop-filter

> Blurs or changes the colors of the area behind an element.

Source: https://skathi.land/css/backdrop-filter/

- Kind: Property (Effects)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/backdrop-filter

## Behavior

- Only `blur()`, `brightness()`, `grayscale()` and `saturate()`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `blur()` | Supported | 0.2.0 |  |
| `brightness()` | Supported | 0.15.0 |  |
| `grayscale()` | Supported | 0.15.0 |  |
| `saturate()` | Supported | 0.13.0 |  |
| `blur(2px)` | Supported | 0.2.0 |  |
| `brightness(2)` | Supported | 0.15.0 |  |
| `grayscale(1)` | Supported | 0.15.0 |  |
| `saturate(180%)` | Supported | 0.13.0 |  |
| `blur(14px) saturate(1.4)` | Supported | 0.2.0 |  |
| `contrast(2)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `sepia(1)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `hue-rotate(10deg)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `invert(1)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `opacity(0.5)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `drop-shadow(0 0 1px red)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Frost a header over scrolling content

Use a translucent background, or the blur behind it does not show.

```css
.app-header {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 48px;
  z-index: 10;
  background: rgb(24 24 27 / 0.6);
  backdrop-filter: blur(16px) saturate(140%);
}
```

### Blur the app behind a modal

```css
.modal-overlay {
  position: fixed;
  inset: 0;
  display: grid;
  place-items: center;
  background: rgb(0 0 0 / 0.3);
  backdrop-filter: blur(8px);
}
```

## Edge cases

- `saturate(0)` gives greyscale. `saturate(1)` preserves the original colors. `saturate(1.4)` and `saturate(140%)` both increase saturation by 40%.
- Functions apply in the order they are written. `brightness(2) blur(8px)` cuts to white before it blurs, so small highlights spread less than with `blur(8px) brightness(2)`.
- Use the color functions without `blur()` for a sharp backdrop.
- Transitions, keyframes and `el.animate()` interpolate two lists function by function when the shorter one names the same functions in the same order as the start of the longer one; `none` goes with any list. Other pairs switch without interpolating.
- The filtered area follows the element's `border-radius` and position under a `transform`.
- Only the first `blur()` applies. A second blur or an unsupported function produces an advisory.
- `getComputedStyle()` lists the functions that apply, in order, with blur in pixels and the others as numbers.

## Limitations

- Use `blur()`, `brightness()`, `grayscale()` and `saturate()`, alone or in a list. Other functions are dropped.

## Related

- [filter](filter.md)
