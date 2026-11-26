# ::-moz-range-thumb

> Selects the thumb of a range input in Firefox.

Source: https://skathi.land/css/pseudo-moz-range-thumb/

- Kind: Pseudo-element (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/::-moz-range-thumb

## Behavior

- Styles range and color inputs.

## Examples

### Recolor the thumb of a seek bar

```css
.seek::-moz-range-thumb {
  width: 10px;
  height: 10px;
  background-color: #ff5c5c;
}
```

## Edge cases

- It styles the same part as `::-webkit-slider-thumb`; rules written with either spelling cascade together by specificity and order.
