# Light

> A light: from a direction or at a point above the surface, with a linear-light colour and an intensity.

Source: https://skathi.land/shaders/light/

- Kind: Struct (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
struct Light
{
    float3 vector;   // directional: towards the light; point: its position (px, px, height px)
    bool isPoint;
    Color color;     // linear light (sk.color)
    float intensity;

    static Light directional(float3 towards, float intensity = 1.0);
    static Light directional(float3 towards, Color color, float intensity);
    static Light point(float3 position, float intensity = 1.0);
    static Light point(float3 position, Color color, float intensity);
    float3 towards(float3 at);   // unit direction from a surface point to the light
    float3 radiance();           // color.linear * intensity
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
