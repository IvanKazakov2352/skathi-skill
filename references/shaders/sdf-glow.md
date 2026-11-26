# Sdf.glow

> A glow outside the shape: 1 on and inside the edge, falling quadratically to exactly 0 at `radius` px.

Source: https://skathi.land/shaders/sdf-glow/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float Sdf.glow(float d, float radius);
```

## Behavior

- It reaches 0 within `radius`, so a `[SkBleed]` of the same length holds all of it.

## Related

- [[SkBleed]](sk-bleed.md)
