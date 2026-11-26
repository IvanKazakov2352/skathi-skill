# Descendant combinator

> Matches elements nested anywhere inside another, written as a space.

Source: https://skathi.land/css/selector-descendant/

- Kind: Selector (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/Descendant_combinator

## Examples

### Size every icon inside the toolbar

```css
.toolbar .icon {
  width: 16px;
  height: 16px;
  color: #9aa0a6;
}
```

## Edge cases

- A popout's content stays in the same tree under its DOM ancestors, so a selector such as `.workspace .palette` still matches it in the popout window.

## Related

- [Child combinator (`>`)](selector-child.md)
