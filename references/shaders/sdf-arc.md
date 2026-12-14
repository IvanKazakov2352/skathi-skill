# Sdf.arc

> An arc of a circle, `halfAngle` radians either side of straight up, `thickness` px wide with round ends.

Source: https://skathi.land/shaders/sdf-arc/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
float arc(float2 p, float radius, float halfAngle, float thickness);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `p` | `float2` | The point, in pixels from the shape's centre (y down). |
| `radius` | `float` | To the middle of the band, pixels. |
| `halfAngle` | `float` | Radians, 0..π; π is a whole ring. |
| `thickness` | `float` | Band width, pixels. |

## Behavior

- A progress ring: `Sdf.arc(Sdf.rotate(p, progress * SK_PI), r, progress * SK_PI, w)` fills clockwise from the top.

## Related

- [Sdf.ring](sdf-ring.md)
- [Sdf.pie](sdf-pie.md)
