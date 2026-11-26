# Composite.SourceOut

> `source-out`: the source where the backdrop is not.

Source: https://skathi.land/shaders/composite-source-out/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 r = composite<Composite.SourceOut>(below, above);   // Fa 1 − αb, Fb 0
```

## Related

- [composite](composite.md)
- [ICompositeOp](i-composite-op.md)
