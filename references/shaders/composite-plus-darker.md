# Composite.PlusDarker

> `plus-darker`: a darkening sum: colour max(0, αo − (αs − cs) − (αb − cb)), alpha min(1, αs + αb).

Source: https://skathi.land/shaders/composite-plus-darker/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

// Composite
struct PlusDarker : ICompositeOp
{
    static float4 apply(float4 below, float4 above);
}
```

## Behavior

- The draft's printed formula does not leave the backdrop unchanged under a transparent source; this is Core Graphics' `plus-darker` (`1 − ((1 − S) + (1 − D))` for opaque layers) carried to premultiplied alpha, which does.

## Examples

### Usage

```slang
float4 r = composite<Composite.PlusDarker>(below, above);   // see notes
```

## Related

- [composite](composite.md)
- [ICompositeOp](i-composite-op.md)
