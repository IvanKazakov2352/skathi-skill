# linearstep

> 0 below `edge0`, 1 above `edge1`, linear between (a clamped `remap` to 0..1). Equal edges give a hard step at `edge0`.

Source: https://skathi.land/shaders/linearstep/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

float linearstep(float edge0, float edge1, float x);
```

## Behavior

- Equal edges make a hard step at `edge0`, never a division by zero.

## Related

- [smootherstep](smootherstep.md)
- [remap](remap.md)
