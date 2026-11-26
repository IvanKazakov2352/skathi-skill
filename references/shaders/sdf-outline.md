# Sdf.outline

> A band `width` px wide centred on the edge, as a shape of its own.

Source: https://skathi.land/shaders/sdf-outline/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float Sdf.outline(float d, float width);
```

## Behavior

- Feed it to any other operation; to just draw a stroke, `Sdf.stroke` is shorter.

## Related

- [Sdf.stroke](sdf-stroke.md)
- [Sdf.ring](sdf-ring.md)
