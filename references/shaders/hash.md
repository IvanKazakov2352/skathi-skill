# hash

> Random floats in [0, 1) for the cell `floor(p)`, from `pcg`: one, two or three values per cell, identical on every backend.

Source: https://skathi.land/shaders/hash/

- Kind: Function (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float hash(float p);   float hash(float2 p);   float hash(float3 p);
float2 hash2(float p); float2 hash2(float2 p); float2 hash2(float3 p);
float3 hash3(float p); float3 hash3(float2 p); float3 hash3(float3 p);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `p` | `float, float2, float3` | Any point of the cell; the cell is `floor(p)`, negative cells included. |

Returns: [0, 1) in steps of 2⁻²⁴: the top 24 bits of the hash, which a float holds exactly.

## Behavior

- Cost: `hash` of a float2 is 2 `pcg`, of a float3 3; `hash2` and `hash3` are one `pcg3d` whatever the dimension.
- Bit-exact across DirectX 12, Metal and wgpu, so a scatter of sparkles or a dissolve sits on the same pixels on every machine.
- Cells beyond ±2³¹ clamp to the last one, where a plain float-to-int conversion would be undefined.

## Examples

### A dissolve that eats the element cell by cell

```slang
import sk;
import sk.noise;

[SkEffect("dissolve")]
struct Dissolve : IEffect
{
    [SkRange(0.0, 1.0)] [SkDefault("0.5")] float amount;

    float4 shade(EffectInput input)
    {
        float keep = step(amount, hash(input.px / 6.0));
        return input.content * keep;
    }
};
```

## Related

- [pcg](pcg.md)
- [ValueNoise](value-noise.md)
