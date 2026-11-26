# Composite.Lighter

> `lighter`: the sum of both, colour and alpha unclamped.

Source: https://skathi.land/shaders/composite-lighter/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 r = composite<Composite.Lighter>(below, above);   // Fa 1, Fb 1
```

## Behavior

- The engine clamps what `shade` returns; use `PlusLighter` to clamp at each step.

## Related

- [composite](composite.md)
- [ICompositeOp](i-composite-op.md)
