# pcg

> An integer hash: one round of the PCG output permutation, uint in, uint out, the same bits on every GPU.

Source: https://skathi.land/shaders/pcg/

- Kind: Function (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.noise;

/// PCG hash of one word (O'Neill's PCG output permutation, one round): uint in, uint out. About 3 multiplies. Bit-exact on every backend.
uint pcg(uint v);
/// PCG of two words, nested: `pcg(v.x + pcg(v.y))`.
uint pcg(uint2 v);
/// PCG of three words, nested: `pcg(v.x + pcg(v.y + pcg(v.z)))`.
uint pcg(uint3 v);
/// Three independent words from three (Jarzynski and Olano's `pcg3d`). About 9 multiplies.
uint3 pcg3d(uint3 v);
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
