# ::view-transition

> The pseudo-element tree a view transition renders: groups, image pairs and old and new snapshots.

Source: https://skathi.land/css/pseudo-view-transition/

- Kind: Pseudo-element (Transitions and animations)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/::view-transition

## Examples

### Slow the default cross-fade

Timing set on a group carries to its image pair and its old and new images unless they set their own.

```css
::view-transition-group(*) {
  animation-duration: 400ms;
  animation-timing-function: ease-in-out;
}
```

### Slide the old page out and the new one in

```css
@keyframes slide-out {
  to {
    transform: translateX(-40px);
    opacity: 0;
  }
}
@keyframes slide-in {
  from {
    transform: translateX(40px);
    opacity: 0;
  }
}
::view-transition-old(root) {
  animation: slide-out 220ms ease-in both;
}
::view-transition-new(root) {
  animation: slide-in 220ms ease-out both;
}
```

## Edge cases

- By default each group animates its size and position over `0.25s` with `animation-fill-mode: both`, `-old()` fades out and `-new()` fades in.
- An element present in only one state has only that image: a new element gets a `::view-transition-new()` and no `-old()`.
- A view transition pseudo-element selector that Skathi cannot compile drops its rule, with an advisory.

## Limitations

- Same-document view transitions only.

## Related

- [View transitions](feature-view-transitions.md)
- [view-transition-name](view-transition-name.md)
