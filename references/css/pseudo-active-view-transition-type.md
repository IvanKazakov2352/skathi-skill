# :active-view-transition-type()

> Matches the root element while a view transition of one of the given types is running.

Source: https://skathi.land/css/pseudo-active-view-transition-type/

- Kind: Pseudo-class (Transitions and animations)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:active-view-transition-type

## Behavior

- The types come from `document.startViewTransition({ update, types })`.

## Examples

### Slide in the direction of navigation

A rule such as `:root:active-view-transition-type(back)::view-transition-new(root)` then picks the slide for each direction.

```ts
function go(page: string, direction: "forward" | "back") {
  document.startViewTransition({
    update: () => router.push(page),
    types: [direction],
  });
}
```

## Related

- [:active-view-transition](pseudo-active-view-transition.md)
- [View transitions](feature-view-transitions.md)
