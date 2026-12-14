# container-type

> Makes an element a query container that `@container` rules can test.

Source: https://skathi.land/css/container-type/

- Kind: Property (Containment and hints)
- Status in Skathi: Partial since 0.4.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/container-type

## Behavior

- The element gets size containment on the queried axes, so its size there does not depend on its content: give a `size` container a height, and an `inline-size` container in a shrink-to-fit place (a flex item that does not grow, an absolutely positioned box) a width.
- A container whose size changes restyles the elements that queried it and lays them out again in the same frame, before `ResizeObserver` callbacks and paint.
- Scroll-state container queries are not supported.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported | 0.4.0 | Not a size container; still a style container. |
| `inline-size` | Supported | 0.4.0 | Queries on the width, with inline-size containment. |
| `size` | Supported | 0.4.0 | Queries on both axes, with size containment. |
| `scroll-state` | Not planned | 0.4.0 | Prints an advisory; the element is not a query container. |

## Examples

### A card that lays itself out by the width it is given

The same card stacks in a narrow sidebar and sits in a row in the main column, whatever the window's width.

```css
.card-slot {
  container-type: inline-size;
}
.card {
  display: flex;
  flex-direction: column;
}
@container (min-width: 480px) {
  .card {
    flex-direction: row;
  }
}
```

## Edge cases

- A `size` container with no `height` is as tall as its padding: its content does not size it.
- An `inline-size` container that is a flex item and does not grow is as narrow as its padding; give it a `width` or `flex: 1`.
- `getComputedStyle(el).containerType` reads `normal`, `inline-size` or `size`; `CSS.supports("container-type", "inline-size")` is `true`.

## Limitations

- Layout containment is not applied: a container still has a baseline and floats can cross it.

## Related

- [container-name](container-name.md)
- [container](container.md)
- [@container](at-container.md)
- [Container query units](unit-container.md)
