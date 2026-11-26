# align-self

> Overrides `align-items` for one flex or grid item.

Source: https://skathi.land/css/align-self/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/align-self

## Examples

### Align your own chat messages to the right

```css
.thread {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
}
.bubble.mine {
  align-self: flex-end;
}
```

## Limitations

- `align-self: auto` and `align-self: normal` cannot undo an earlier value.

## Related

- [align-items](align-items.md)
- [place-self](place-self.md)
