# Color

> A colour: linear-light sRGB with straight alpha. Built by a constructor named after what you hold.

Source: https://skathi.land/shaders/color/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
import sk.color;

struct Color
{
    float3 linear;   // linear sRGB (D65); 1.0 is SDR white, above it HDR
    float alpha;     // straight, 0..1
};
```

## Behavior

- The encoding is in the type: a `Color` is always linear light and straight alpha, whatever it was built from. Build one with `fromSrgb`, `fromPremultiplied`, `fromLinear`, `fromHex` or `from<S>`, and turn it back with the matching `toSrgb`, `toPremultiplied`, `toLinear` or `to<S>`.
- `linear` is not clamped. Values above 1.0 (an HDR backdrop) and below 0 (outside the sRGB gamut) survive every conversion that can carry them: linear sRGB, XYZ, Lab, LCH, OKLab and OKLCH. The engine clamps what `shade` returns.
- Every method returns a new `Color`; none changes the one it is called on.
- Only what an effect calls reaches its compiled shader: an unused method costs nothing.

## Examples

### Tint the backdrop and keep text readable

```slang
import sk;
import sk.color;

[SkEffect("tinted-glass")]
struct TintedGlass : IEffect
{
    [SkColor] [SkDefault("#3d7fff")] float4 tint;
    [SkLength] [SkBackdropRadius] [SkDefault("12")] float blur;

    float4 shade(EffectInput input)
    {
        Color back = Color.fromPremultiplied(input.backdrop);
        Color glass = back.mix<Oklch>(Color.fromSrgb(tint), 0.35);
        // White text sits on this glass: darken until it reads at 4.5:1.
        Color white = Color.fromHex(0xffffff);
        for (int i = 0; i < 4 && glass.contrast(white) < 4.5; i++)
            glass = glass.darken(0.08);
        return glass.withAlpha(1.0).toPremultiplied();
    }
};
```

## Related

- [Color.fromSrgb](color-from-srgb.md)
- [Color.fromPremultiplied](color-from-premultiplied.md)
- [Color.toPremultiplied](color-to-premultiplied.md)
- [Color.mix](color-mix.md)
