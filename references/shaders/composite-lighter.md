# Composite.Lighter

> `lighter`: the sum of both, colour and alpha unclamped.

Source: https://skathi.land/shaders/composite-lighter/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

// Composite
struct Lighter : ICompositeOp
{
    static float4 apply(float4 below, float4 above);
}
```

## Behavior

- The engine clamps what `shade` returns; use `PlusLighter` to clamp at each step.

## Examples

### Usage

```slang
float4 r = composite<Composite.Lighter>(below, above);   // Fa 1, Fb 1
```

## Related

- [composite](composite.md)
- [ICompositeOp](i-composite-op.md)
