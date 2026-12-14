# addLight

> Light added to a colour: in sRGB-encoded values on a premultiplied pixel (cheap, for highlights), or in linear light on a `Color`.

Source: https://skathi.land/shaders/add-light/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.light;

/// `amount` of white light added to a premultiplied, sRGB-encoded pixel, raising its alpha as much: `rgb + amount`, `a + amount (1 - a)`. Adds in encoded values, not light: the cheap form effects use for highlights, where the exact curve does not show.
float4 addLight(float4 premultiplied, float amount);
/// Linear `light` added to a colour, in light: the colour's premultiplied radiance plus `light`, its alpha raised by the brightest channel of it.
Color addLight(Color c, float3 light);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `premultiplied` | `float4` | A premultiplied, sRGB-encoded pixel: a kernel's result, `input.backdrop`. |
| `amount` | `float` | White to add: `rgb + amount`, alpha raised by `amount × (1 − a)`. |
| `c, light` | `Color, float3` | A colour and linear radiance to add to its premultiplied light. |

Returns: The brighter pixel or colour; alpha rises so a highlight shows over transparency too.

## Behavior

- The `float4` form adds in encoded values, not light: brighter in the shadows than physics says, which is what a glint on glass should look like anyway.

## Examples

### A glint on the backdrop

```slang
float3 n = bevelNormal(input.sd, screenGradient(input.sd), 12.0);
return addLight(RawBackdrop(input).at(input.px), 0.3 * lobe(n, normalize(float3(-0.4, -0.6, 0.7)), 12.0));
```

## Related

- [Surface](surface.md)
- [blinnPhong](blinn-phong.md)
