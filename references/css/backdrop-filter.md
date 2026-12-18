# backdrop-filter

> Blurs or changes the saturation of the area behind an element.

Source: https://skathi.land/css/backdrop-filter/

- Kind: Property (Effects)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/backdrop-filter

## Behavior

- Only `blur()` and `saturate()`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `blur()` | Supported | 0.2.0 |  |
| `saturate()` | Supported | 0.13.0 |  |
| `blur(2px)` | Supported | 0.2.0 |  |
| `saturate(180%)` | Supported | 0.13.0 |  |
| `blur(14px) saturate(1.4)` | Supported | 0.2.0 |  |
| `grayscale(1)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `brightness(2)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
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
- Use `saturate()` alone for a sharp backdrop. In either order with `blur()`, saturation applies to the blurred pixels.
- Transitions and keyframes interpolate both values. An omitted `saturate()` starts or ends at `1`, and an omitted `blur()` at `0px`.
- The filtered area follows the element's `border-radius` and position under a `transform`.
- Only the first `blur()` applies. A second blur or an unsupported function produces an advisory.
- `getComputedStyle()` lists blur in pixels followed by saturation as a number. It omits unchanged components and returns `none` when both are neutral.

## Limitations

- Use `blur()` and `saturate()` alone or together in either order. Other functions are dropped.

## Related

- [filter](filter.md)
