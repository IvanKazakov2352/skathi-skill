# Surface

> A surface's normal, thickness, index of refraction and roughness, with the refraction, Fresnel and GGX specular that follow from them.

Source: https://skathi.land/shaders/surface/

- Kind: Struct (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.light;

struct Surface
{
    /// Unit normal, pixel space (z towards the viewer).
    float3 normal;
    /// How thick the material is, in pixels: how far refraction carries the view ray.
    float thickness;
    /// Index of refraction: 1.5 glass, 1.33 water.
    float ior;
    /// Perceptual roughness, 0 (mirror) .. 1.
    float roughness;
    /// A surface with these properties.
    static Surface create(float3 normal, float thickness = 0.0, float ior = 1.5, float roughness = 0.2);
    /// `refractionOffset(normal, thickness, ior)`: add it to `input.px` to read what is behind.
    float2 refraction();
    /// The Fresnel reflectance towards the viewer, Schlick with f0 from the ior. Range [f0, 1].
    float fresnel();
    /// The specular light reflected to the viewer from `light` (GGX), linear radiance, for a surface point at `at` (x, y pixels, z height; only a point light uses it).
    float3 specular(Light light, float3 at = float3(0.0, 0.0, 0.0));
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
