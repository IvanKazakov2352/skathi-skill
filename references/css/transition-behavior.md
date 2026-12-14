# transition-behavior

> Sets whether properties with discrete values, such as `display`, transition.

Source: https://skathi.land/css/transition-behavior/

- Kind: Property (Transitions and animations)
- Status in Skathi: Partial since 0.7.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/transition-behavior

## Behavior

- The keyword also works in each entry of the `transition` shorthand. Overflow values switch halfway through eased progress. Display and content visibility keep content visible through exit transitions.
- Discrete display, content visibility, cursor, flex flow and overflow.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported | 0.7.0 |  |
| `allow-discrete` | Supported | 0.7.0 |  |
| `normal, allow-discrete` | Supported | 0.7.0 |  |

## Edge cases

- Each entry of a transition list can allow discrete values. A later matching entry controls the property.
- A transition to display: none leaves the box in layout through the end of its active duration.

## Limitations

- Discrete transitions cover `display`, `content-visibility`, keyword `cursor`, `flex-flow`, and `overflow`.

## Related

- [transition](transition.md)
- [display](display.md)
- [content-visibility](content-visibility.md)
- [cursor](cursor.md)
- [flex-flow](flex-flow.md)
- [overflow](overflow.md)
- [@starting-style](at-starting-style.md)
