# DOMMatrix

> A 2D or 3D transformation matrix.

Source: https://skathi.land/web-platform/dom-matrix/

- Kind: Interface (Graphics and media)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/DOMMatrix
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/geometry.rs)

## Syntax

```ts
interface DOMMatrix {
    a: number;
    b: number;
    c: number;
    d: number;
    e: number;
    f: number;
    m11: number;
    m12: number;
    m21: number;
    m22: number;
    m41: number;
    m42: number;
    readonly is2D: boolean;
    readonly isIdentity: boolean;
    inverse(): DOMMatrix;
    toFloat32Array(): Float32Array;
    toFloat64Array(): Float64Array;
}
new DOMMatrix(init?: DOMMatrix2DInit | ArrayLike<number>): DOMMatrix
```

## Additional instance members

| Kind | Members |
| --- | --- |
| Methods | `preMultiplySelf`, `invertSelf`, `setMatrixValue` |

## Examples

### Pan and zoom a canvas with one matrix

```ts
let view = new DOMMatrix();

function zoomAt(x: number, y: number, factor: number) {
  view = new DOMMatrix().translate(x, y).scale(factor).translate(-x, -y).multiply(view);
}

function draw() {
  ctx.setTransform(view);
  drawScene(ctx);
}

function toScene(x: number, y: number): DOMPoint {
  return view.inverse().transformPoint(new DOMPoint(x, y));
}
```

## Edge cases

- `inverse()` of a matrix that cannot be inverted has every value `NaN` and `is2D` `false`; its `toString()` throws `InvalidStateError`.
- `is2D` stays `false` once a 3D operation is applied, even if a later one undoes it.
- `ctx.setTransform(matrix)` ignores a matrix with a non-finite value.
- `fromFloat32Array` and `fromFloat64Array` take 6 or 16 elements; other lengths throw a `TypeError`.

## Limitations

- `new DOMMatrix("rotate(45deg)")` and `setMatrixValue()` throw a `TypeError`: CSS transform strings are not parsed. Pass 6 or 16 numbers, or chain `translate`, `rotate` and `scale`.

## Types

### DOMMatrix2DInit

```ts
type DOMMatrix2DInit = {
    a: number;
    b?: number;
    c?: number;
    d?: number;
    e?: number;
    f?: number;
} | {
    m11: number;
    m12?: number;
    m21?: number;
    m22?: number;
    m41?: number;
    m42?: number;
};
```

## Related

- [DOMPoint](dom-point.md)
