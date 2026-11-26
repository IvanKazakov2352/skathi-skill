# ICompositeOp

> A compositing operator: premultiplied source and backdrop in, premultiplied result out.

Source: https://skathi.land/shaders/i-composite-op/

- Kind: Interface (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
interface ICompositeOp
{
    static float4 apply(float4 below, float4 above);
};
```

## Related

- [composite](composite.md)
