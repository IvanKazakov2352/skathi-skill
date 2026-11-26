# Child combinator (`>`)

> Matches elements that are direct children of another.

Source: https://skathi.land/css/selector-child/

- Kind: Selector (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/Child_combinator

## Examples

### Indent nested menu levels only

```css
.menu > li {
  padding: 4px 8px;
}
.menu > li > ul {
  padding-left: 12px;
}
```

## Related

- [Descendant combinator](selector-descendant.md)
