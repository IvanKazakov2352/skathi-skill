# Path2D

> A reusable path for a 2D canvas context.

Source: https://skathi.land/web-platform/path2d/

- Kind: Interface (Graphics and media)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Path2D
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/path2d.rs)

## Instance members

| Kind | Members |
| --- | --- |
| Methods | `moveTo`, `lineTo`, `closePath`, `bezierCurveTo`, `quadraticCurveTo`, `arc`, `arcTo`, `ellipse`, `rect`, `roundRect`, `addPath`, `toSegments` |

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

## Related

- [Canvas 2D](canvas-2d.md)
