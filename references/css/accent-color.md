# accent-color

> Sets the accent color of form controls, such as the filled part of a range input.

Source: https://skathi.land/css/accent-color/

- Kind: Property (Interaction)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/accent-color

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `red` | Supported | 0.2.0 |  |

## Examples

### Brand a volume slider

```css
input[type="range"].volume {
  width: 160px;
  accent-color: #e8710a;
}
```

### Take the accent from a theme token

```css
.settings {
  --brand: #7c4dff;
}
.settings input[type="range"] {
  accent-color: var(--brand);
}
```

## Edge cases

- On `<input type="range">` it colours the thumb and the filled part of the track. `auto` uses `#0075ff`.
- On a checked checkbox or radio button it colours the box and the dot. They take it from the nearest ancestor that sets it, so one rule on a form colours all of them.
- A `background` in a `::-webkit-slider-thumb` rule overrides the accent colour on the thumb, and a styled `::-webkit-slider-runnable-track` drops the filled part.

## Limitations

- Range inputs, checkboxes and radio buttons read it; other controls keep their default color.
