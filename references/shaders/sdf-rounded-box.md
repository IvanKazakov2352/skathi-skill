# Sdf.roundedBox

> A box with rounded corners, one radius for all or one per corner in CSS order.

Source: https://skathi.land/shaders/sdf-rounded-box/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float Sdf.roundedBox(float2 p, float2 halfSize, float radius);
float Sdf.roundedBox(float2 p, float2 halfSize, float4 radii);   // top-left, top-right, bottom-right, bottom-left
```

| Parameter | Type | Description |
| --- | --- | --- |
| `p` | `float2` | The point, in pixels from the shape's centre (y down). |
| `halfSize` | `float2` | Half the width and height, pixels. |
| `radii` | `float4` | Corner radii, pixels, in `border-radius` order (y down). |

## Behavior

- Each radius is clamped to 0..min(halfSize): a pill is `Sdf.roundedBox(p, h, h.y)`.
- Unlike `sk_quad_sdf` it takes its corners in CSS order directly and sits at the origin.

## Related

- [sk_quad_sdf](sk-quad-sdf.md)
- [Sdf.roundedBoxGradient](sdf-rounded-box-gradient.md)
