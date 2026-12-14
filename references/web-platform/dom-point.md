# DOMPoint

> A 2D or 3D point.

Source: https://skathi.land/web-platform/dom-point/

- Kind: Interface (Graphics and media)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/DOMPoint
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/geometry.rs)

## Instance members

| Kind | Members |
| --- | --- |
| Writable properties | `x`, `y`, `z`, `w` |

## Examples

### Rotate a point around a pivot

```ts
const pivot = new DOMPoint(200, 150);
const turn = new DOMMatrix().translate(pivot.x, pivot.y).rotate(30).translate(-pivot.x, -pivot.y);
const tip = new DOMPoint(260, 150).matrixTransform(turn);
ctx.lineTo(tip.x, tip.y);
```

## Related

- [DOMMatrix](dom-matrix.md)
