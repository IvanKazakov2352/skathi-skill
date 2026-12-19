# transition-property

> Sets which properties transition when their values change.

Source: https://skathi.land/css/transition-property/

- Kind: Property (Transitions and animations)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/transition-property

## Behavior

- Name a registered property such as `--progress` or include it with `all`. Transition events report the property name and `getComputedStyle()` returns the current value.
- With `allow-discrete`, an unregistered custom property switches halfway through eased progress.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `opacity` | Supported | 0.2.0 |  |

## Examples

### Animate a chip's colours and let its size snap

The padding change snaps because `padding` is not in the list.

```css
.chip {
  transition-property: background-color, color, border-color;
  transition-duration: 120ms;
  transition-timing-function: ease-out;
}
.chip.selected {
  background-color: #e8f0fe;
  color: #1967d2;
  border-color: #1967d2;
  padding: 4px 14px;
}
```

## Edge cases

- Shorthand names expand to their longhands: `padding` covers the four sides, `border-radius` the four corners, `gap` both gaps, `border` the colour and the four widths, and `margin-inline` or `padding-block` their two physical sides.
- `all` covers every interpolated property except `--shading`; name `--shading` in the list to animate it.
- When a property is listed twice, or after `all`, the last entry's timing wins.
- Narrowing the list while a transition runs stops the dropped properties at their end values, and removing `transition` stops all of them. No `transitionend` fires for a stopped property.
- Colours interpolate premultiplied in sRGB, so a fade in from `transparent` keeps the target hue instead of passing through grey.

## Related

- [transition](transition.md)
- [@property](at-property.md)
- [transition-behavior](transition-behavior.md)
