# ISdf

> A whole distance field as a value, for the helpers that sample it more than once: `gradient`, `normal`, `scaled`.

Source: https://skathi.land/shaders/i-sdf/

- Kind: Interface (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
interface ISdf
{
    float distance(float2 p);
};
```

## Behavior

- Shapes and combinators are functions, not `ISdf` types: a composed shape as nested generic types compiled to about twice the code of the same calls, and read worse. Wrap a composed shape in one struct when a helper needs it.

## Examples

### Light a shape by its normal

```slang
import sk;
import sk.sdf;

struct Pill : ISdf
{
    float2 halfSize;
    float distance(float2 p) { return Sdf.roundedBox(p, halfSize, halfSize.y); }
};

[SkEffect("lit-pill")]
struct LitPill : IEffect
{
    float4 shade(EffectInput input)
    {
        Pill pill = { input.size * 0.5 - 1.0 };
        float2 p = input.px - input.size * 0.5;
        float2 n = Sdf.normal(pill, p);
        float light = 0.6 + 0.4 * dot(n, normalize(float2(-1.0, -1.0)));
        return float4(light, light, light, 1.0) * Sdf.coverage(pill.distance(p));
    }
};
```

## Related

- [Sdf.gradient](sdf-gradient.md)
- [Sdf.scaled](sdf-scaled.md)
