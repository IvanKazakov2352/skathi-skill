# Sdf.coverage

> Antialiased fill, 0..1: one pixel of feather centred on the edge.

Source: https://skathi.land/shaders/sdf-coverage/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float Sdf.coverage(float d);
```

## Behavior

- The same ramp as `input.aa` and the engine's own coverage, so a shape drawn with it lines up with the element's edge.

## Related

- [EffectInput.aa](effect-input-aa.md)
- [Sdf.stroke](sdf-stroke.md)
