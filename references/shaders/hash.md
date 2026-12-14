# hash

> Random floats in [0, 1) for the cell `floor(p)`, from `pcg`: one, two or three values per cell, identical on every backend.

Source: https://skathi.land/shaders/hash/

- Kind: Function (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.noise;

/// A float in [0, 1) for the cell `floor(p)`: the same bits on every backend. Unlike `sk_hash12`, whose float arithmetic rounds differently from one GPU to another.
float hash(float p);
/// A float in [0, 1) for the cell `floor(p)`. 2 `pcg`.
float hash(float2 p);
/// A float in [0, 1) for the cell `floor(p)`. 3 `pcg`.
float hash(float3 p);
/// Two independent floats in [0, 1) for the cell `floor(p)`. One `pcg3d`.
float2 hash2(float p);
/// Two independent floats in [0, 1) for the cell `floor(p)`. One `pcg3d`.
float2 hash2(float2 p);
/// Two independent floats in [0, 1) for the cell `floor(p)`. One `pcg3d`.
float2 hash2(float3 p);
/// Three independent floats in [0, 1) for the cell `floor(p)`. One `pcg3d`.
float3 hash3(float p);
/// Three independent floats in [0, 1) for the cell `floor(p)`. One `pcg3d`.
float3 hash3(float2 p);
/// Three independent floats in [0, 1) for the cell `floor(p)`. One `pcg3d`.
float3 hash3(float3 p);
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
