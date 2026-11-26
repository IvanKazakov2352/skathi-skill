# sk_palette

> Inigo Quilez's cosine palette, `a + b * cos(2π (c t + d))`.

Source: https://skathi.land/shaders/sk-palette/

- Kind: Function (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float3 sk_palette(float t, float3 a, float3 b, float3 c, float3 d);
```
