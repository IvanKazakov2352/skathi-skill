# pcg

> An integer hash: one round of the PCG output permutation, uint in, uint out, the same bits on every GPU.

Source: https://skathi.land/shaders/pcg/

- Kind: Function (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
import sk.noise;

uint pcg(uint v);
uint pcg(uint2 v);    // pcg(v.x + pcg(v.y))
uint pcg(uint3 v);    // pcg(v.x + pcg(v.y + pcg(v.z)))
uint3 pcg3d(uint3 v); // three independent words at once
```

| Parameter | Type | Description |
| --- | --- | --- |
| `v` | `uint, uint2, uint3` | The words to hash: a pixel, a cell, a frame count. |

Returns: A uint whose every bit is about equally likely to be set; `pcg3d` returns three.

## Behavior

- Integer multiplies, adds, shifts and xors only, so DirectX 12, Metal and wgpu agree bit for bit; the test suite checks it on each.
- Cost: about 3 multiplies for `pcg`, 9 for `pcg3d`. `pcg3d` is the cheaper way to get several values for one cell.
- `sk_hash12` from `sk` hashes with float arithmetic, which rounds differently from one GPU to another: a pattern built on it shifts between machines. Use `hash` for anything that must match.

## Examples

### A random colour per 16 px tile

```slang
import sk;
import sk.noise;

[SkEffect("tile-confetti")]
struct TileConfetti : IEffect
{
    float4 shade(EffectInput input)
    {
        uint3 bits = pcg3d(uint3(uint2(input.px / 16.0), 7u));
        float3 rgb = float3(bits >> 8u) / 16777216.0;
        return float4(rgb, 1.0) * input.coverage;
    }
};
```

## Related

- [hash](hash.md)
