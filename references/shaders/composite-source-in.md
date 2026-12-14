# Composite.SourceIn

> `source-in`: the source where the backdrop is.

Source: https://skathi.land/shaders/composite-source-in/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

// Composite
struct SourceIn : ICompositeOp
{
    static float4 apply(float4 below, float4 above);
}
```

## Examples

### Usage

```slang
float4 r = composite<Composite.SourceIn>(below, above);   // Fa αb, Fb 0
```

## Related

- [composite](composite.md)
- [ICompositeOp](i-composite-op.md)
