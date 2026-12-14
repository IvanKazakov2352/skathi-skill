# Color

> A colour: linear-light sRGB with straight (not premultiplied) alpha. Build one with a `from...` constructor named after what you hold.

Source: https://skathi.land/shaders/color/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

struct Color
{
    /// Linear sRGB (D65). 1.0 is SDR white; values above it are HDR.
    float3 linear;
    /// Straight alpha, 0..1.
    float alpha;
    static Color fromSrgb(float4 rgba);
    static Color fromSrgb(float3 rgb);
    static Color fromPremultiplied(float4 rgba);
    static Color fromLinear(float4 rgba);
    static Color fromLinear(float3 rgb);
    static Color fromHex(uint rrggbb, float alpha = 1.0);
    static Color from<S : IColorSpace>(float3 coords, float alpha = 1.0);
    float4 toSrgb();
    float4 toPremultiplied();
    float4 toLinear();
    float3 to<S : IColorSpace>();
    Color withAlpha(float a);
    Color withHue(float degrees);
    Color lighten(float amount);
    Color darken(float amount);
    Color saturate(float amount);
    Color desaturate(float amount);
    Color grayscale();
    Color invert();
    Color rotate(float degrees);
    Color mix<S : IColorSpace>(Color other, float t, HueInterpolation hue = HueInterpolation.Shorter);
    Color mix(Color other, float t);
    float luminance();
    float contrast(Color other);
    float brightness();
    bool isDark();
    bool isLight();
    float deltaEOK(Color other);
    float deltaE2000(Color other);
    Color[2] complementary();
    Color[3] analogous();
    Color[3] triadic();
    Color[4] tetradic();
    Color[3] splitComplementary();
}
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
