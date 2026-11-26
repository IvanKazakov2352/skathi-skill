# Subsequent-sibling combinator (`~`)

> Matches elements that follow another sibling, not necessarily directly.

Source: https://skathi.land/css/selector-subsequent-sibling/

- Kind: Selector (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/Subsequent-sibling_combinator

## Examples

### Dim the wizard steps after the current one

```css
.step.current ~ .step {
  opacity: 0.5;
}
```

## Edge cases

- A user-action state left of `~`, as in `.a:hover ~ .b`, drops the rule with an advisory; set a class from a pointer event instead.

## Related

- [Next-sibling combinator (`+`)](selector-next-sibling.md)
