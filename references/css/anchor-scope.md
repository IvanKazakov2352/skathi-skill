# anchor-scope

> Keeps anchor names from being seen outside an element, or found outside it.

Source: https://skathi.land/css/anchor-scope/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.15.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.15: Arrived in 0.15.0.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/anchor-scope

## Behavior

- Set it on the root of a component that is on the page more than once.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `all` | Supported | 0.15.0 |  |
| `--a, --b` | Supported | 0.15.0 |  |

## Examples

### Give every row its own menu anchor

```css
.row {
  anchor-scope: --row-actions;
}
.row .actions {
  anchor-name: --row-actions;
}
.row .menu {
  position: fixed;
  position-anchor: --row-actions;
  position-area: bottom span-left;
}
```

## Related

- [anchor-name](anchor-name.md)
- [position-anchor](position-anchor.md)
