# Light

> A light: directional (from a direction) or point (at a position above the surface), with a linear-light colour times intensity.

Source: https://skathi.land/shaders/light/

- Kind: Struct (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.light;

struct Light
{
    /// Directional: the unit direction towards the light. Point: the light's position (x, y in pixels, z its height above the surface in pixels).
    float3 vector;
    /// Whether `vector` is a position.
    bool isPoint;
    /// The colour, linear light.
    Color color;
    /// Multiplies `color`; 1 is a light of that colour at full strength.
    float intensity;
    /// A light from a direction (normalised here): `Light.directional(float3(-1.0, -1.0, 1.5))`.
    static Light directional(float3 towards, float intensity = 1.0);
    /// A coloured light from a direction.
    static Light directional(float3 towards, Color color, float intensity);
    /// A white light at a position: (x, y) in the element's pixels, z the height above it.
    static Light point(float3 position, float intensity = 1.0);
    /// A coloured light at a position.
    static Light point(float3 position, Color color, float intensity);
    /// The unit direction from a surface point (x, y pixels, z height) to the light.
    float3 towards(float3 at);
    /// The light's radiance, linear: colour times intensity.
    float3 radiance();
}
```

## Behavior

- Directions are normalised for you. A point light's direction changes over the element; a directional light's does not.

## Examples

### A warm point light

```slang
Light lamp = Light.point(float3(input.size * 0.3, 60.0), Color.fromHex(0xffd08a), 1.2);
float3 n = bevelNormal(input.sd, screenGradient(input.sd), 16.0);
float3 l = lamp.towards(float3(input.px, 0.0));
return Color.fromLinear(lamp.radiance() * lambert(n, l)).toPremultiplied() * input.coverage;
```

## Related

- [Surface](surface.md)
- [lambert](lambert.md)
- [ggx](ggx.md)
