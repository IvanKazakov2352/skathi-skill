# ColorRamp

> A ramp of up to `N` colours, evenly spaced or at explicit positions in ascending order.

Source: https://skathi.land/shaders/color-ramp/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.13.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.13: Arrived in 0.13.0.
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

struct ColorRamp<let N : int>
{
    /// Evenly spaced straight sRGB stops, as supplied by SkColors.
    static ColorRamp<N> fromSrgb(float4 stops[N], int count);
    __init(Color colors[N], int count);
    __init(Color colors[N], int count, float positions[N]);
    /// Mix adjacent stops in `S`. At a shared position the last stop wins.
    Color at<S : IColorSpace>(float t, HueInterpolation hue = HueInterpolation.Shorter);
    Color at(float t);
}
```

## Behavior

- Choose a positive capacity `N` at compile time. The first `count` colours are active, with `count` clamped to 0..N. Zero returns transparent black and one returns the sole colour everywhere.
- For [SkColors](sk-colors.md) fields, call `ColorRamp<N>.fromSrgb(palette.stops, palette.count)`. It converts each straight sRGB stop with `Color.fromSrgb`.
- By default the active stops span 0..1 at equal intervals. To place them yourself, pass `N` positions in 0..1 in nondecreasing order. Before the first active stop and after the last, the end colours extend unchanged.
- Stops at the same position make a hard edge. The first sets the colour approaching from the left and the last sets the colour at the edge.
- `at<S>(t)` uses `Color.mix<S>` between neighbours, with the same optional hue direction. `at(t)` defaults to OKLab. Premultiplication keeps a fade to transparent black from darkening the visible colour.

## Examples

### Place the middle colour a quarter of the way across

```slang
Color stops[3] = { Color.fromHex(0x15204a), Color.fromHex(0xb24b94), Color.fromHex(0xffcd74) };
ColorRamp<3> ramp = ColorRamp<3>(stops, 3, { 0.0, 0.25, 1.0 });
return ramp.at<Oklab>(input.local.x).toPremultiplied();
```

## Related

- [Color.mix](color-mix.md)
- [HueInterpolation](hue-interpolation.md)
- [IColorSpace](i-color-space.md)
