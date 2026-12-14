# Composite.DestinationAtop

> `destination-atop`: the backdrop over the source, only inside the source.

Source: https://skathi.land/shaders/composite-destination-atop/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

// Composite
struct DestinationAtop : ICompositeOp
{
    static float4 apply(float4 below, float4 above);
}
```

## Examples

### Usage

```slang
float4 r = composite<Composite.DestinationAtop>(below, above);   // Fa 1 − αb, Fb αs
```

## Related

- [composite](composite.md)
- [ICompositeOp](i-composite-op.md)
