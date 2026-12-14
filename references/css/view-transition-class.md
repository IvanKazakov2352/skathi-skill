# view-transition-class

> Gives an element's view transition group one or more class names, so one `::view-transition-group(*.name)` rule styles them all.

Source: https://skathi.land/css/view-transition-class/

- Kind: Property (Transitions and animations)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/view-transition-class

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `card` | Supported | 0.2.0 |  |
| `a b` | Supported | 0.2.0 |  |

## Examples

### Time every card's move with one rule

Each card still needs its own `view-transition-name`; the class only groups them for styling.

```css
.card {
  view-transition-class: card;
}
::view-transition-group(*.card) {
  animation-duration: 350ms;
  animation-timing-function: ease-out;
}
```

## Limitations

- Same-document view transitions only.

## Related

- [view-transition-name](view-transition-name.md)
- [::view-transition](pseudo-view-transition.md)
