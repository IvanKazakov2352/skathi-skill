# sk_value_noise

> Value noise on a unit lattice, smoothstep-interpolated, 0..1; `sk_fbm` sums three octaves of it.

Source: https://skathi.land/shaders/sk-value-noise/

- Kind: Function (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

/// Value noise on a unit lattice, smoothstep-interpolated.
float sk_value_noise(float2 p);
/// Three octaves of value noise. Unrolled: no `Sample` is involved, but a fixed trip count keeps the generated HLSL flat.
float sk_fbm(float2 p);
```
