# Color.mix

> CSS `color-mix(in <space>, this, other t)`: premultiplied interpolation in any colour space, with a hue method.

Source: https://skathi.land/shaders/color-mix/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
Color mix<S : IColorSpace>(Color other, float t, HueInterpolation hue = HueInterpolation.Shorter);
Color mix(Color other, float t);   // mix<Oklab>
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

- [HueInterpolation](hue-interpolation.md)
- [IColorSpace](i-color-space.md)
