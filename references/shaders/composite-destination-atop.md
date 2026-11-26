# Composite.DestinationAtop

> `destination-atop`: the backdrop over the source, only inside the source.

Source: https://skathi.land/shaders/composite-destination-atop/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 r = composite<Composite.DestinationAtop>(below, above);   // Fa 1 − αb, Fb αs
```

## Related

- [composite](composite.md)
- [ICompositeOp](i-composite-op.md)
