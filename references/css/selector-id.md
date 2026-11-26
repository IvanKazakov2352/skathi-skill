# ID selector

> Matches the element with a given `id`, such as `#main`.

Source: https://skathi.land/css/selector-id/

- Kind: Selector (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/ID_selectors

## Examples

### Size the sidebar and the scrolling content region

```css
#sidebar {
  width: 240px;
  flex-shrink: 0;
}
#content {
  flex: 1;
  min-width: 0;
  overflow: auto;
}
```
