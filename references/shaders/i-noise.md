# INoise

> A noise over the plane, passed as a type to `fbm`, `turbulence`, `ridged`, `warp` and `curl`: `Perlin`, `Simplex`, `ValueNoise` or your own.

Source: https://skathi.land/shaders/i-noise/

- Kind: Interface (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
interface INoise
{
    static float at(float2 p);           // [-1, 1]
    static float3 derivatives(float2 p); // (value, d/dx, d/dy)
}

interface INoise3
{
    static float at(float3 p);
    static float4 derivatives(float3 p); // (value, d/dx, d/dy, d/dz)
}
```

## Behavior

- A noise is a type, not a value, so `fbm<Simplex>(p)` compiles to the same code as a loop written by hand around `Simplex.at`: the measured output differs by under 1 %.
- A struct of your own with these two static functions works with every fractal; `derivatives` only has to be right if you call `fbmDerivatives` or `curl` with it.

## Examples

### A noise of your own: stripes bent by simplex

```slang
import sk;
import sk.noise;

struct Stripes : INoise
{
    static float at(float2 p) { return sin(p.x * 3.0 + 2.0 * Simplex.at(p)); }
    static float3 derivatives(float2 p)
    {
        float3 s = Simplex.derivatives(p);
        float c = cos(p.x * 3.0 + 2.0 * s.x);
        return float3(sin(p.x * 3.0 + 2.0 * s.x), c * (3.0 + 2.0 * s.y), c * 2.0 * s.z);
    }
};

[SkEffect("marble")]
struct Marble : IEffect
{
    float4 shade(EffectInput input)
    {
        float v = fbm<Stripes>(input.px / 80.0, 4.0) * 0.5 + 0.5;
        return float4(v, v, v, 1.0) * input.coverage;
    }
};
```

## Related

- [fbm](fbm.md)
- [Perlin](perlin.md)
- [Simplex](simplex.md)
- [ValueNoise](value-noise.md)
