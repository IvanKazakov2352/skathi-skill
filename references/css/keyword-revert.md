# revert

> Rolls a property back to the value of the previous cascade origin, such as the user-agent stylesheet.

Source: https://skathi.land/css/keyword-revert/

- Kind: Feature (Values and units)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/revert

## Behavior

- Works on custom properties.

## Examples

### Drop a local token override

Inside `.dialog`, a `.danger` element takes `--accent` from its parent instead of its own red.

```css
:root {
  --accent: #7aa2ff;
}
.danger {
  --accent: #ff5c5c;
}
.dialog .danger {
  --accent: revert;
}
```

## Edge cases

- On a custom property, `revert` takes the parent's value; on one registered with `@property` and `inherits: false`, it takes the `initial-value`.

## Limitations

- On other properties it is not applied, with an advisory.

## Related

- [inherit](keyword-inherit.md)
- [initial](keyword-initial.md)
- [unset](keyword-unset.md)
