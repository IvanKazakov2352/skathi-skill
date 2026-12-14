# Composite.Xor

> `xor`: each layer where the other is not.

Source: https://skathi.land/shaders/composite-xor/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

// Composite
struct Xor : ICompositeOp
{
    static float4 apply(float4 below, float4 above);
}
```

## Examples

### Usage

```slang
float4 r = composite<Composite.Xor>(below, above);   // Fa 1 − αb, Fb 1 − αs
```

## Related

- [composite](composite.md)
- [ICompositeOp](i-composite-op.md)
