# convert

> Coordinates in one space converted to another: `convert<Lab, Oklch>(lab)`.

Source: https://skathi.land/shaders/convert/

- Kind: Function (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float3 convert<From : IColorSpace, To : IColorSpace>(float3 c);
```
