# ::-moz-range-track

> Selects the track of a range input in Firefox.

Source: https://skathi.land/css/pseudo-moz-range-track/

- Kind: Pseudo-element (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/::-moz-range-track

## Behavior

- Styles range and color inputs.

## Examples

### Thicken the track of a seek bar

```css
.seek::-moz-range-track {
  height: 6px;
  border-radius: 3px;
  background-color: #3a3f47;
}
```

## Edge cases

- It styles the same part as `::-webkit-slider-runnable-track`; rules written with either spelling cascade together by specificity and order.
