# Sdf

> 2D signed distance fields in pixels: shapes, ways to combine and repeat them, and antialiased fills, strokes and glows from a distance.

Source: https://skathi.land/shaders/sdf/

- Kind: Namespace (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

namespace Sdf
{
    float circle(float2 p, float radius);
    float box(float2 p, float2 halfSize);
    float roundedBox(float2 p, float2 halfSize, float4 radii);
    float roundedBox(float2 p, float2 halfSize, float radius);
    float ellipse(float2 p, float2 radii);
    float segment(float2 p, float2 a, float2 b);
    float capsule(float2 p, float2 a, float2 b, float radius);
    float triangle(float2 p, float2 a, float2 b, float2 c);
    float polygon(float2 p, float radius, int sides);
    float star(float2 p, float radius, int points, float innerRadius);
    float arc(float2 p, float radius, float halfAngle, float thickness);
    float ring(float2 p, float radius, float thickness);
    float pie(float2 p, float radius, float halfAngle);
    float halfPlane(float2 p, float2 point, float2 normal);
    float cross(float2 p, float halfLength, float halfWidth);
    float union(float a, float b);
    float intersection(float a, float b);
    float subtraction(float a, float b);
    float xor(float a, float b);
    float smoothUnion(float a, float b, float radius);
    float smoothIntersection(float a, float b, float radius);
    float smoothSubtraction(float a, float b, float radius);
    float inflate(float d, float amount);
    float outline(float d, float width);
    float2 translate(float2 p, float2 offset);
    float2 rotate(float2 p, float radians);
    float2 mirror(float2 p, float2 normal);
    float2 repeat(float2 p, float2 spacing);
    float2 repeat(float2 p, float2 spacing, int2 count);
    float2 polarRepeat(float2 p, int count);
    float scaled<S : ISdf>(S shape, float2 p, float factor);
    float coverage(float d);
    float stroke(float d, float width, StrokeAlign align = StrokeAlign.Center);
    float feather(float d, float width);
    float glow(float d, float radius);
    float2 gradient<S : ISdf>(S field, float2 p, float h = 0.5);
    float2 normal<S : ISdf>(S field, float2 p, float h = 0.5);
    float2 circleGradient(float2 p);
    float2 roundedBoxGradient(float2 p, float2 halfSize, float4 radii);
    float2 boxGradient(float2 p, float2 halfSize);
}
```

## Behavior

- Distances follow `input.sd`: device pixels, negative inside, y down. Shapes sit at the origin; move the point (`p - centre`), not the shape.
- Every shape is exact, the true Euclidean distance inside and out, unless its page says otherwise. Combinations are exact outside a union and inside an intersection, which keeps coverage and strokes right at the edge.
- Everything is a plain function in the `Sdf` namespace: the same code on every backend, and only what an effect calls reaches its shader.

## Examples

### Usage

```slang
import sk.sdf;

float d = Sdf.roundedBox(p, halfSize, 12.0);   // < 0 inside, 0 on the edge, > 0 outside
float a = Sdf.coverage(d);                      // 0..1, antialiased
```

### A badge with a dot, an inner stroke and a soft shadow

```slang
import sk;
import sk.sdf;

/// A rounded body with a dot welded to its top-right corner.
float badge(float2 p, float2 extent)
{
    float body = Sdf.roundedBox(p, extent, 10.0);
    float dot = Sdf.circle(p - float2(extent.x - 4.0, -extent.y + 4.0), 7.0);
    return Sdf.smoothUnion(body, dot, 4.0);
}

[SkEffect("sdf-badge")]
struct SdfBadge : IEffect
{
    [SkColor] [SkDefault("#2b6cff")] float4 fill;
    [SkLength] [SkBleed] [SkDefault("12")] float shadow;

    float4 shade(EffectInput input)
    {
        float2 p = input.px - input.size * 0.5;
        float2 extent = input.size * 0.5 - 8.0;
        float d = badge(p, extent);
        float drop = badge(Sdf.translate(p, float2(0.0, 3.0)), extent);
        float4 under = float4(0.0, 0.0, 0.0, 0.35) * Sdf.glow(drop, shadow);
        float4 body = sk_premultiply(fill) * Sdf.coverage(d);
        float4 ring = float4(1.0, 1.0, 1.0, 1.0) * (0.6 * Sdf.stroke(d, 1.5, StrokeAlign.Inside));
        return sk_over(sk_over(under, body), ring);
    }
};
```

## Related

- [ISdf](i-sdf.md)
- [Sdf.coverage](sdf-coverage.md)
- [EffectInput.aa](effect-input-aa.md)
- [sk_quad_sdf](sk-quad-sdf.md)
