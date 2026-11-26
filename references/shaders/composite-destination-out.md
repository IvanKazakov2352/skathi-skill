# Composite.DestinationOut

> `destination-out`: the backdrop where the source is not: an eraser.

Source: https://skathi.land/shaders/composite-destination-out/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 r = composite<Composite.DestinationOut>(below, above);   // Fa 0, Fb 1 − αs
```

## Related

- [composite](composite.md)
- [ICompositeOp](i-composite-op.md)
