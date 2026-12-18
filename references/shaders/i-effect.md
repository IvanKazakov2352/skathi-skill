# IEffect

> Implement `shade` to colour a pixel. Override `straightAlpha` for straight-alpha output or `update` to write history.

Source: https://skathi.land/shaders/i-effect/

- Kind: Interface (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

interface IEffect
{
    /// Returns the colour for this pixel — PREMULTIPLIED, unless the effect overrides `straightAlpha`.
    float4 shade(EffectInput input);
    /// Opt into authoring in STRAIGHT alpha:
    static bool straightAlpha();
    /// With `[SkHistory]`: the state to store for this texel, read back next step through `input.history`. Raw: not premultiplied, clamped or covered, kept at 16-bit float precision. Defaults to `shade`.
    float4 update(EffectInput input);
}
```

## Behavior

- `shade` returns this pixel's colour, premultiplied and sRGB-encoded, unless `straightAlpha` says otherwise.
- An enum field takes one float slot. Use the default `int` or `uint` as its underlying type and case values that fit exactly in a float. The wrapper converts the slot back to the enum before calling `shade`.
- `static override bool straightAlpha() { return true; }` makes the engine premultiply what `shade` returns; it is resolved at compile time and costs nothing.
- `update` computes the next `[SkHistory]` state for a texel; it runs with `input.historyPass` set and never reads the backdrop.
- After `shade` the engine clamps the colour to valid premultiplied 0..1, applies the element's coverage, opacity and clip, and for a backdrop effect restores the untouched backdrop outside the coverage. An effect cannot skip it.

## Examples

### Choose a shape with CSS

Write `--shading: pattern(0.8, soft-dots)`. The Slang case name and its kebab-case form both ignore ASCII case. The declared number `4` works too. Omitting the shape selects `Corners`. During a transition the shape switches halfway while the amount interpolates.

```slang
import sk;

enum Shape { Corners, SoftDots = 4 }

[SkEffect("pattern")]
struct Pattern : IEffect
{
    float amount;
    [SkOptional] [SkDefault("corners")] Shape shape;

    float4 shade(EffectInput input)
    {
        float d = length(frac(input.px / 16.0) - 0.5);
        float mask = shape == Shape.SoftDots ? 1 - smoothstep(0.1, 0.4, d) : step(0.5, d);
        return float4(1, 1, 1, 1) * (mask * amount);
    }
};
```

### Author in straight alpha

```slang
import sk;
import sk.color;

[SkEffect("wash")]
struct Wash : IEffect
{
    [SkColor] [SkDefault("#ff8a3d80")] float4 color;

    static override bool straightAlpha() { return true; }

    float4 shade(EffectInput input)
    {
        return Color.fromSrgb(color).lighten(input.local.y * 0.3).toSrgb();
    }
};
```

## Related

- [EffectInput](effect-input.md)
- [[SkEffect]](sk-effect.md)
