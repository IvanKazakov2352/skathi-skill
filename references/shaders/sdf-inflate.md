# Sdf.inflate

> The shape grown by `amount` px (negative shrinks); corners round as they grow.

Source: https://skathi.land/shaders/sdf-inflate/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float Sdf.inflate(float d, float amount);
```

## Behavior

- Growing is exact outside the shape and shrinking inside it; a negative amount is an inset.
