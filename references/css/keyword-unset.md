# unset

> Resets a property to `inherit` if it inherits, or to `initial` if it does not.

Source: https://skathi.land/css/keyword-unset/

- Kind: Feature (Values and units)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/unset

## Behavior

- Works on the insets (`top`, `inset` and the others, where it is `auto`) and on custom properties.

## Examples

### Move a drawer from the right edge to the left

```css
.drawer {
  position: absolute;
  top: 0;
  bottom: 0;
  right: 0;
}
.drawer.left {
  right: unset;
  left: 0;
}
```

## Edge cases

- On a custom property, `unset` takes the parent's value; on one registered with `@property` and `inherits: false`, it takes the `initial-value`.

## Limitations

- On other properties it is not applied, with an advisory.

## Instead

Write the initial value itself, such as `none` or `auto`.

## Related

- [inherit](keyword-inherit.md)
- [initial](keyword-initial.md)
- [revert](keyword-revert.md)
