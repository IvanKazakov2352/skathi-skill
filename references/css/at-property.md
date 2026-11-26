# @property

> Registers a custom property with a syntax, inheritance and initial value.

Source: https://skathi.land/css/at-property/

- Kind: At-rule (At-rules)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@property

## Behavior

- `<percentage>` registrations are supported, and those custom properties then animate in `@keyframes`.

## Examples

### Sweep a shimmer across a loading skeleton

```css
@property --shine {
  syntax: "<percentage>";
  inherits: false;
  initial-value: 0%;
}
@keyframes shimmer {
  to {
    --shine: 100%;
  }
}
.skeleton {
  background-image: linear-gradient(90deg, #2a2d33, #3a3e46, #2a2d33);
  background-size: 200% 100%;
  background-position: var(--shine) 0;
  animation: shimmer 1.2s linear infinite;
}
```

## Edge cases

- With `inherits: false`, an element that does not set the property itself gets the `initial-value`, whatever its parent sets.
- A `<percentage>` registration whose `initial-value` is missing or not a percentage is not registered, and no advisory is printed.
- A declaration of the property marked `!important` on the element wins over the animation, as in browsers.
- `CSS.registerProperty()` does nothing and prints an advisory; register the property with `@property` in a stylesheet.

## Limitations

- Other syntaxes are ignored and the property stays unregistered.
- Transitions and `element.animate()` do not interpolate a registered property; it snaps to its end value.

## Related

- [Custom properties (`--*`)](custom-properties.md)
- [Tailwind CSS 4](feature-tailwind-4.md)
