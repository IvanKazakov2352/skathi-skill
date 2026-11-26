# initial

> Sets a property to its initial value.

Source: https://skathi.land/css/keyword-initial/

- Kind: Feature (Values and units)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/initial

## Behavior

- Works on the insets (`top`, `inset` and the others, where it is `auto`), on `text-shadow` and on custom properties.

## Examples

### Re-dock a toast from the top to the bottom

```css
.toast {
  position: absolute;
  top: 16px;
  right: 16px;
}
.toast.bottom {
  top: initial;
  bottom: 16px;
}
```

### Remove an inherited text shadow

```css
.hero-title {
  text-shadow: 0 1px 2px #00000066;
}
.hero-title .badge {
  text-shadow: initial;
}
```

## Edge cases

- `text-shadow: initial` removes every shadow, as `none` does.
- `--name: initial` leaves a custom property unset, so `var(--name, fallback)` takes the fallback.

## Limitations

- On other properties it is not applied, with an advisory.

## Instead

Write the initial value itself, such as `none` or `auto`.

## Related

- [inherit](keyword-inherit.md)
- [unset](keyword-unset.md)
- [revert](keyword-revert.md)
