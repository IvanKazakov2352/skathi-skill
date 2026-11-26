# :active-view-transition

> Matches the root element while a view transition is running.

Source: https://skathi.land/css/pseudo-active-view-transition/

- Kind: Pseudo-class (Transitions and animations)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:active-view-transition

## Examples

### Ignore clicks while a transition runs

```css
:root:active-view-transition .task-list {
  pointer-events: none;
}
```

## Related

- [:active-view-transition-type()](pseudo-active-view-transition-type.md)
- [View transitions](feature-view-transitions.md)
