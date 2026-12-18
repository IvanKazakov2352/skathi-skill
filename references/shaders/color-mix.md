# Color.mix

> CSS `color-mix(in S, this, other t)`: `t` 0 is this colour, 1 is `other`. Premultiplied interpolation; a powerless hue takes the other colour's.

Source: https://skathi.land/shaders/color-mix/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

// Color
/// CSS `color-mix(in S, this, other t)`: `t` 0 is this colour, 1 is `other`. Premultiplied interpolation; a powerless hue takes the other colour's.
Color mix<S : IColorSpace>(Color other, float t, HueInterpolation hue = HueInterpolation.Shorter);
/// `mix<Oklab>`: CSS `color-mix(in oklab, ...)`, the default interpolation space.
Color mix(Color other, float t);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `S` | `IColorSpace` | The interpolation space. Without it, `Oklab`, the CSS default. |
| `other` | `Color` | The colour at `t = 1`. |
| `t` | `float` | 0 is this colour, 1 is `other`; outside 0..1 extrapolates. |
| `hue` (optional) | `HueInterpolation` | For a polar space: which way round the hue goes. Default: `Shorter`. |

## Behavior

- As CSS Color 4: components are premultiplied by alpha before interpolating and divided by the mixed alpha after; in a polar space the hue is not premultiplied.
- A powerless hue, that of a grey, takes the other colour's, so mixing white into red in OKLCH stays red, not a detour through hue 0.

## Examples

### A gradient that turns the hue the long way

```slang
Color start = Color.fromSrgb(a);
Color end = Color.fromSrgb(b);
Color mixed = start.mix<Oklch>(end, input.local.x, HueInterpolation.Longer);
return mixed.toPremultiplied();
```

## Related

- [ColorRamp](color-ramp.md)
- [HueInterpolation](hue-interpolation.md)
- [IColorSpace](i-color-space.md)
