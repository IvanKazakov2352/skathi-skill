# Path2D

> A reusable path for a 2D canvas context.

Source: https://skathi.land/web-platform/path2d/

- Kind: Interface (Graphics and media)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Path2D
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/path2d.rs)

## Syntax

```ts
interface Path2D extends CanvasPath {
    addPath(path: Path2D, transform?: DOMMatrix2DInit): void;
    toSegments(): Float64Array;
}
new Path2D(path?: Path2D | string): Path2D
```

## Examples

### Hit-test map markers on a canvas

`isPointInPath` takes bitmap pixels and applies the current transform to the path, so on a canvas scaled by `devicePixelRatio` the pointer offsets are scaled too.

```ts
const markers = cities.map((city) => {
  const path = new Path2D();
  path.arc(city.x, city.y, 8, 0, Math.PI * 2);
  return { city, path };
});

canvas.addEventListener("click", (e) => {
  const box = canvas.getBoundingClientRect();
  const x = (e.clientX - box.left) * devicePixelRatio;
  const y = (e.clientY - box.top) * devicePixelRatio;
  const hit = markers.find((m) => ctx.isPointInPath(m.path, x, y));
  if (hit) openCity(hit.city);
});
```

### Draw an icon from SVG path data

```ts
const check = new Path2D("M4 12l5 5L20 6");
ctx.lineWidth = 2;
ctx.lineCap = "round";
ctx.stroke(check);
```

## Edge cases

- SVG path data stops at the first error and keeps everything before it, as SVG does.
- A negative radius in `arc`, `ellipse` or `roundRect` throws `IndexSizeError`.

## Types

### CanvasPath

```ts
interface CanvasPath {
    closePath(): void;
    moveTo(x: number, y: number): void;
    lineTo(x: number, y: number): void;
    quadraticCurveTo(cpx: number, cpy: number, x: number, y: number): void;
    bezierCurveTo(cp1x: number, cp1y: number, cp2x: number, cp2y: number, x: number, y: number): void;
    arcTo(x1: number, y1: number, x2: number, y2: number, radius: number): void;
    arc(x: number, y: number, radius: number, startAngle: number, endAngle: number, counterclockwise?: boolean): void;
    ellipse(x: number, y: number, radiusX: number, radiusY: number, rotation: number, startAngle: number, endAngle: number, counterclockwise?: boolean): void;
    rect(x: number, y: number, w: number, h: number): void;
    roundRect(x: number, y: number, w: number, h: number, radii?: CanvasRadius | CanvasRadius[]): void;
}
```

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

- [Canvas 2D](canvas-2d.md)
