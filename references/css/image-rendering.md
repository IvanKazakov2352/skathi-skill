# image-rendering

> Sets the scaling algorithm used for images, such as smooth or pixelated.

Source: https://skathi.land/css/image-rendering/

- Kind: Property (Generated content and lists)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/image-rendering

## Behavior

- Native surfaces use bounded Catmull–Rom for enlargement with `auto` and nearest-neighbour with `pixelated`.
- A `<canvas>` is scaled with bilinear filtering, and with nearest-neighbour under `pixelated`.
- A stylesheet inside an SVG can set `image-rendering: pixelated` on an SVG `<image>`.
- Sets the sampling filter on native surfaces.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 | Bounded Catmull–Rom for enlargement on native surfaces. |
| `pixelated` | Supported | 0.2.0 | Nearest-neighbour on native surfaces and on a `<canvas>`. |
| `crisp-edges` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Edge cases

- On `<sk-surface>`, `auto` enlarges the native frame using bounded Catmull–Rom and `pixelated` selects its nearest source texel. The property inherits from ancestors.
- Ordinary `<img>` elements and canvases use their own sampling paths. The SVG renderer also accepts `image-rendering: pixelated` on an SVG `<image>` child.

## Limitations

- App stylesheets cannot change the sampling of an `<img>`.
