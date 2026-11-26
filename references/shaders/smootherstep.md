# smootherstep

> Perlin's 6x⁵ − 15x⁴ + 10x³ between two edges: `smoothstep` with flat second derivatives at the ends too.

Source: https://skathi.land/shaders/smootherstep/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float smootherstep(float edge0, float edge1, float x);
```

## Related

- [linearstep](linearstep.md)
- [inverseSmoothstep](inverse-smoothstep.md)
