# Composite.SourceOut

> `source-out`: the source where the backdrop is not.

Source: https://skathi.land/shaders/composite-source-out/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

// Composite
struct SourceOut : ICompositeOp
{
    static float4 apply(float4 below, float4 above);
}
```

## Examples

### Usage

```slang
float4 r = composite<Composite.SourceOut>(below, above);   // Fa 1 − αb, Fb 0
```

## Related

- [composite](composite.md)
- [ICompositeOp](i-composite-op.md)
