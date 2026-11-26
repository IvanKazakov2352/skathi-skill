# ::-webkit-slider-thumb

> Selects the thumb of a range input in WebKit and Blink browsers.

Source: https://skathi.land/css/pseudo-webkit-slider-thumb/

- Kind: Pseudo-element (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/::-webkit-slider-thumb

## Behavior

- Styles range and color inputs.

## Examples

### Grow a zoom slider's thumb under the pointer

```css
.zoom::-webkit-slider-thumb {
  width: 14px;
  height: 14px;
  background-color: #e6e8eb;
}
.zoom:hover::-webkit-slider-thumb {
  width: 16px;
  height: 16px;
}
```

## Edge cases

- The default thumb is a 16px circle in the input's `accent-color`; `width` and `height` resize it.
- The engine positions the thumb on the track: `top`, `left`, `margin-top` and `margin-left` on it are overwritten, so the WebKit `margin-top: -6px` centering trick is not needed.
- `:hover`, `:active` and `:focus-visible` before it follow the whole input, not the thumb alone.
