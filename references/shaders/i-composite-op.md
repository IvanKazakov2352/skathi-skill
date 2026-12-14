# ICompositeOp

> A compositing operator: premultiplied `above` (the source) with premultiplied `below` (the backdrop), premultiplied out.

Source: https://skathi.land/shaders/i-composite-op/

- Kind: Interface (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

interface ICompositeOp
{
    static float4 apply(float4 below, float4 above);
}
```

## Related

- [composite](composite.md)
