# @function

> Defines a custom function that returns a value computed from its arguments.

Source: https://skathi.land/css/at-function/

- Kind: At-rule (At-rules)
- Status in Skathi: Supported since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@function

## Behavior

- Parameters take an optional type (`<length>`, `<color>`, `type(<number> | auto)`, `*`) and an optional default, which may read an earlier parameter. `returns` sets the result's type.
- The body holds `result` and local custom properties, which can read the parameters and the calling element's custom properties, and `@media`, `@supports` and `@container` blocks around them. Containers are the calling element's.
- An argument or result that does not match its type, an unknown function, a missing argument and a function that calls itself make the declaration invalid at computed-value time, as with `var()`.
- With several definitions of one name, the last one whose `@media` condition holds wins.

## Limitations

- Arguments and results are substituted as written once their type is checked, not as computed values: an `em` in an argument resolves where the result is used.
- A definition inside a top-level `@container` block applies regardless of the container.
- Definitions are not ordered by `@layer`, which is not supported.

## Related

- [<dashed-function>](dashed-function.md)
- [var()](function-var.md)
- [Custom properties (`--*`)](custom-properties.md)
- [@property](at-property.md)
