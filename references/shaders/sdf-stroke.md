# Sdf.stroke

> Antialiased coverage of a stroke `width` px wide inside, centred on or outside the edge.

Source: https://skathi.land/shaders/sdf-stroke/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
float stroke(float d, float width, StrokeAlign align = StrokeAlign.Center);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `d` | `float` | The distance. |
| `width` | `float` | Pixels. |
| `align` (optional) | `StrokeAlign` | `Inside`, `Center` or `Outside`. Default: `Center`. |

## Behavior

- An inside stroke with the same `d` as the fill sits flush with it, like a CSS `border`.

## Related

- [StrokeAlign](stroke-align.md)
- [Sdf.outline](sdf-outline.md)
