# @property

> Registers a custom property with a syntax, inheritance and initial value.

Source: https://skathi.land/css/at-property/

- Kind: At-rule (At-rules)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@property

## Behavior

- Typed properties store computed values. For example, an inherited `2em` length keeps the pixel size it had on the parent. The universal syntax `*` keeps token text.
- A missing value uses the registered initial value unless the property inherits a value from its parent. With `*` and no initial value, `var()` can supply a fallback.
- Transitions and `@keyframes` interpolate numbers, integers, lengths, percentages, colors, angles, times, transforms and compatible lists. Declarations that read the property through `var()` follow each frame.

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
- Typed registrations require a valid `initial-value`. A value that becomes invalid after variable substitution falls back to the inherited or initial value.
- A declaration of the property marked `!important` on the element wins over the animation, as in browsers.
- The initial value must compute independently of the element. Use an absolute length such as `12px` or a viewport length such as `2vw`. Font and container units depend on other styles.
- `CSS.registerProperty()` throws `SyntaxError` for invalid syntax or initial values and `InvalidModificationError` for a duplicate registration.

## Limitations

- `element.animate()` does not interpolate registered custom properties.

## Related

- [Custom properties (`--*`)](custom-properties.md)
- [Tailwind CSS 4](feature-tailwind-4.md)
