# Surface

> A surface's normal, thickness, index of refraction and roughness, with the refraction, Fresnel and GGX specular that follow from them.

Source: https://skathi.land/shaders/surface/

- Kind: Struct (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
struct Surface
{
    float3 normal;
    float thickness;   // px
    float ior;
    float roughness;   // 0..1

    static Surface create(float3 normal, float thickness = 0.0, float ior = 1.5, float roughness = 0.2);
    float2 refraction();                                    // refractionOffset(normal, thickness, ior)
    float fresnel();                                        // Schlick, f0 from ior
    float3 specular(Light light, float3 at = float3(0.0)); // ggx(...) * light.radiance()
}
```

## Behavior

- Saves passing the same four values to each call; there is no `shade` that does everything, because a single combinator made the showcase's glass longer, not shorter.

## Examples

### Glass with a coloured light

```slang
Surface glass = Surface.create(bevelNormal(input.sd, screenGradient(input.sd), 16.0), 20.0);
Light sun = Light.directional(float3(-0.5, -0.7, 0.6), Color.fromHex(0xfff2d6), 2.0);
Color seen = Color.fromPremultiplied(RawBackdrop(input).at(input.px + glass.refraction()));
return addLight(seen, sun.radiance() * glass.fresnel() + glass.specular(sun)).toPremultiplied() * input.coverage;
```

## Related

- [Light](light.md)
- [refractionOffset](refraction-offset.md)
- [ggx](ggx.md)
- [fresnelSchlick](fresnel-schlick.md)
