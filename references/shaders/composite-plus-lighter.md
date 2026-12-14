# Composite.PlusLighter

> `plus-lighter`: the sum, colour and alpha at most 1.

Source: https://skathi.land/shaders/composite-plus-lighter/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

// Composite
struct PlusLighter : ICompositeOp
{
    static float4 apply(float4 below, float4 above);
}
```

## Behavior

- The value of CSS `mix-blend-mode: plus-lighter`, which cross-fades two layers without a dip in the middle.

## Examples

### Usage

```slang
float4 r = composite<Composite.PlusLighter>(below, above);   // min(1, cs + cb)
```

## Related

- [composite](composite.md)
- [ICompositeOp](i-composite-op.md)
