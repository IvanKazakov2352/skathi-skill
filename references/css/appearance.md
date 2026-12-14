# appearance

> Sets whether a form control is drawn with its native look.

Source: https://skathi.land/css/appearance/

- Kind: Property (Interaction)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/appearance

## Behavior

- `none` strips a form control's native look.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `auto` | Supported | 0.2.0 |  |

## Examples

### Draw a filter select without the native chevron

```css
select.filter {
  appearance: none;
  padding: 4px 8px;
  border: 1px solid #dadce0;
  border-radius: 6px;
  background-color: #ffffff;
}
```

### Restyle a volume slider

```css
input[type="range"].volume {
  appearance: none;
  accent-color: #e8710a;
}
input[type="range"].volume::-webkit-slider-runnable-track {
  height: 6px;
  border-radius: 3px;
  background-color: #3c4043;
}
input[type="range"].volume::-webkit-slider-thumb {
  width: 14px;
  height: 14px;
}
```

## Edge cases

- On `<select>`, `none` removes the chevron and the internal padding drawn around the selected label.
- On `<input type="range">`, `none` removes the grey track and its filled part; the thumb stays, in `accent-color`.
- On a checkbox or radio button, `none` removes the box, the check mark and the dot: the input draws only its own background, border and `::before`.
- Any value other than `none`, such as `auto` or `menulist-button`, keeps the native look.
- `-webkit-appearance` is read as `appearance`; `-moz-appearance` is not.
