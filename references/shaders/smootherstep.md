# smootherstep

> Ken Perlin's 6x⁵ − 15x⁴ + 10x³ between `edge0` and `edge1`, clamped like `smoothstep`; its first and second derivatives are 0 at both ends.

Source: https://skathi.land/shaders/smootherstep/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

float smootherstep(float edge0, float edge1, float x);
```

## Related

- [linearstep](linearstep.md)
- [inverseSmoothstep](inverse-smoothstep.md)
