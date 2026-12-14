# INoise

> A noise over the plane, passed as a type to `fbm`, `turbulence`, `ridged`, `warp` and `curl`: `Perlin`, `Simplex`, `ValueNoise` or your own.

Source: https://skathi.land/shaders/i-noise/

- Kind: Interface (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.noise;

/// A noise over the plane: `at` in [-1, 1], and its value with its gradient. `fbm`, `turbulence`, `ridged`, `warp` and `curl` take one as a type: `fbm<Simplex>(p)`.
interface INoise
{
    /// The noise at p, in [-1, 1].
    static float at(float2 p);
    /// (value, d/dx, d/dy) at p; the value as `at`.
    static float3 derivatives(float2 p);
}
/// A noise over space; `fbm<Perlin>(float3(p, t))` animates a 2D pattern without sliding.
interface INoise3
{
    /// The noise at p, in [-1, 1].
    static float at(float3 p);
    /// (value, d/dx, d/dy, d/dz) at p.
    static float4 derivatives(float3 p);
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
