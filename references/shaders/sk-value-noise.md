# sk_value_noise

> Value noise on a unit lattice, smoothstep-interpolated, 0..1; `sk_fbm` sums three octaves of it.

Source: https://skathi.land/shaders/sk-value-noise/

- Kind: Function (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float sk_value_noise(float2 p);
float sk_fbm(float2 p);
```
