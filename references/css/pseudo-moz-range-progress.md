# ::-moz-range-progress

> Selects the filled part of a range input's track in Firefox.

Source: https://skathi.land/css/pseudo-moz-range-progress/

- Kind: Pseudo-element (Selectors)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/::-moz-range-progress

## Examples

### Instead: color the filled part of a seek bar

A styled `::-moz-range-track` or `::-webkit-slider-runnable-track` drops the filled part, so leave the track unstyled.

```css
.seek {
  accent-color: #e8710a;
}
```

## Limitations

- Matches nothing, without an advisory.

## Instead

Color the filled part with `accent-color`.

## Related

- [accent-color](accent-color.md)
