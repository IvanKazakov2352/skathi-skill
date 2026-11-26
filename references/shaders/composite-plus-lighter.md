# Composite.PlusLighter

> `plus-lighter`: the sum, colour and alpha at most 1.

Source: https://skathi.land/shaders/composite-plus-lighter/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 r = composite<Composite.PlusLighter>(below, above);   // min(1, cs + cb)
```

## Behavior

- The value of CSS `mix-blend-mode: plus-lighter`, which cross-fades two layers without a dip in the middle.

## Related

- [composite](composite.md)
- [ICompositeOp](i-composite-op.md)
