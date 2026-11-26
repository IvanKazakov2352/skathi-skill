# linearstep

> 0 below `edge0`, 1 above `edge1`, linear between: `smoothstep` without the curve.

Source: https://skathi.land/shaders/linearstep/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float linearstep(float edge0, float edge1, float x);
```

## Behavior

- Equal edges make a hard step at `edge0`, never a division by zero.

## Related

- [smootherstep](smootherstep.md)
- [remap](remap.md)
