# order

> Sets the order an item is laid out in within a flex or grid container.

Source: https://skathi.land/css/order/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/order

## Behavior

- Works in flex and grid containers.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0` | Supported | 0.2.0 |  |
| `-1` | Supported | 0.2.0 |  |

## Examples

### Move the primary action first in narrow windows

```css
.actions {
  display: flex;
  gap: 8px;
}
@media (max-width: 600px) {
  .actions .primary {
    order: -1;
  }
}
```

## Edge cases

- Items with equal `order` keep their document order, and a negative value places an item before the items left at `0`.
- Changing an item's `order` from script, for example by swapping its class, reflows the container.
