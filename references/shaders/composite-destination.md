# Composite.Destination

> `destination`: the backdrop alone.

Source: https://skathi.land/shaders/composite-destination/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

// Composite
struct Destination : ICompositeOp
{
    static float4 apply(float4 below, float4 above);
}
```

## Examples

### Usage

```slang
float4 r = composite<Composite.Destination>(below, above);   // Fa 0, Fb 1
```

## Related

- [composite](composite.md)
- [ICompositeOp](i-composite-op.md)
