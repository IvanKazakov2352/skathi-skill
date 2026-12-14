# Composite.SourceAtop

> `source-atop`: the source over the backdrop, only inside the backdrop.

Source: https://skathi.land/shaders/composite-source-atop/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

// Composite
struct SourceAtop : ICompositeOp
{
    static float4 apply(float4 below, float4 above);
}
```

## Examples

### Usage

```slang
float4 r = composite<Composite.SourceAtop>(below, above);   // Fa αb, Fb 1 − αs
```

## Related

- [composite](composite.md)
- [ICompositeOp](i-composite-op.md)
