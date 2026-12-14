# Composite.DestinationOver

> `destination-over`: the backdrop over the source.

Source: https://skathi.land/shaders/composite-destination-over/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

// Composite
struct DestinationOver : ICompositeOp
{
    static float4 apply(float4 below, float4 above);
}
```

## Examples

### Usage

```slang
float4 r = composite<Composite.DestinationOver>(below, above);   // Fa 1 − αb, Fb 1
```

## Related

- [composite](composite.md)
- [ICompositeOp](i-composite-op.md)
