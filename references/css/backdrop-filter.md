# backdrop-filter

> Applies graphical effects such as blur to the area behind an element.

Source: https://skathi.land/css/backdrop-filter/

- Kind: Property (Effects)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/backdrop-filter

## Behavior

- Only `blur()`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `blur()` | Supported | 0.2.0 |  |
| `none` | Supported | 0.2.0 |  |
| `blur(2px)` | Supported | 0.2.0 |  |
| `grayscale(1)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `saturate(180%)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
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
  backdrop-filter: blur(16px);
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

- The blurred area follows the element's `border-radius`.
- Under a `transform`, the blur is drawn where the box is drawn.
- Only the first `blur()` applies; a second one is dropped with an advisory.
- `backdrop-filter` does not transition; it snaps to the new value.
- `getComputedStyle(el).getPropertyValue("backdrop-filter")` reads `blur(<n>px)` or `none`.

## Limitations

- Only `blur()` applies; other functions are dropped.

## Related

- [filter](filter.md)
