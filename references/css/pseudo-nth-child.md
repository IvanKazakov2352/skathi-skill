# :nth-child()

> Matches elements by their position among their siblings.

Source: https://skathi.land/css/pseudo-nth-child/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:nth-child

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `:nth-child(… of S)` | Not planned | 0.2.0 |  |

## Examples

### Stripe the rows of a list

```css
.row:nth-child(even) {
  background-color: #1d2025;
}
```

### Emphasize the first three recent files

```css
.recent-file:nth-child(-n + 3) {
  font-weight: 600;
}
```

## Edge cases

- In `querySelector()` and `matches()`, the `of S` form matches nothing and logs an advisory; nothing is thrown.

## Related

- [:nth-last-child()](pseudo-nth-last-child.md)
- [:nth-of-type()](pseudo-nth-of-type.md)
