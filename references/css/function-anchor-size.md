# anchor-size()

> Returns a size of an anchor element, for sizing a positioned element.

Source: https://skathi.land/css/function-anchor-size/

- Kind: Function (Values and units)
- Status in Skathi: Supported since 0.15.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.15: Arrived in 0.15.0.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/anchor-size

## Behavior

- Works in `width`, `height`, their `min-*` and `max-*`, the insets and the margins of an `absolute` or `fixed` box.
- `anchor-size(--name width)` names the anchor and the size. Without a name it reads the one in `position-anchor`; without a size, the one of the property's own axis.
- The second argument is used when there is no such anchor. Without it the property is `auto`, and a margin is 0.

## Limitations

- Not applied in `@keyframes` and `element.animate()`.

## Related

- [anchor()](function-anchor.md)
- [anchor-name](anchor-name.md)
- [position-anchor](position-anchor.md)
